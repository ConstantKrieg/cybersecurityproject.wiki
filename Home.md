
Cyber Security Project


I have created a simple web application where users can create an account, log in and add some tasks with name and some details which the application will then store in to a database. There are some security flaws in my application which I will now go through.



 Broken Authentication and Session Management

Now passwords are not sent over an encrypted connection in account creation and in  logging in. The javascript snippet just takes the credentials from the form and sends them to the back-end REST interface as they are. So for example someone who is listening the server where this application is running with for example WireShark, would see every password and username pair when users are logging in or registering. This can be seen by pressing F12 on Google Chrome before logging in and then choosing the network tab. Now when you press the log in button you’ll see the password as plain text in the request that is sent to the backend.

This would need to be fixed with encryption and implementing HTTPS as the application layer protocol. In Spring this would mean that in SecurityConfiguration-class  there would be an autowired config that assigns an encrypter to the UserDetailsService that the SecurityConfiguration is using. This can be done like this:

@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception
{    auth.userDetailsService(userDetailsService).passwordEncoder(accService.passwordEncoder()); 
}

To get HTTPS you’ll need to apply for an SSL certificate for your server.




 Insecure Direct Object References

This can be seen after logging in. When an user logs in the server will redirect it to its own page. The identification is done using the user’s database id which can be seen in the URI. When the page loads javascript will then read the URI, split it into parts and find the id. It then makes a REST-call with that id to the backend. Because this is all client side it can be altered from the browser and another id may be entered in the URI field which leads to you seeing someone else’s tasks. 


This can be fixed by implementing a session that will have the current user stored and only that users data would be accessible. Also some function level access control would be wise to implement which leads us to the next flaw



  3. Missing function level access control

The NoteController which is a REST-controller that handles only JSON formatted notes back and forth with the client does not have any access control. This means that it will save every task sent to the backend to database. Like said in previous flaw, the id is taken by the javascript from the URI so it’s easy to change the id in the browser. This will then result to saving your task to someone else or you being able to retrieve someone else’s tasks. This can be seen by logging in with your account, changing the id in the URI to something else and if another user’s page is shown then adding a note from that page. 

This could be fixed by again implementing a session which has the current user that is logged in stored. When and note is added it would be then confirmed in the backend that the user currently logged in is the same one that the tasks accountId refers to. This would also need to be implemented in the GET-functionality where the tasks are retrieved by their accountId.


  4.Security misconfiguration

The most blatant one is when trying to save two users with the same username. After trying to add the second one a warning will show that this username already exists. This would be fine however when opening the the console with F12 and choosing the network tab you can see that the response is  having a message like :

{"timestamp":1514557693240,"status":500,"error":"Internal Server Error","exception":"org.springframework.dao.DataIntegrityViolationException","message":"could not execute statement; SQL [n/a]; constraint [\"UK_GEX1LMAQPG0IR5G1F5EFTYAA1_INDEX_E ON PUBLIC.ACCOUNT(USERNAME) VALUES ('username', 1)\"; SQL statement: insert into account (id, password, username) values (null, ?, ?) [23505-193]]; nested exception is org.hibernate.exception.ConstraintViolationException: could not execute statement","path":"/users/reg"} 

This shows the table in the database and the unique constraint key it has generated. Of course in this application there isn’t much anyone could do with that but in general these kinds of flaws should be avoided

This could be done by implementing exception handling by writing a custom ExceptionMapper in Spring for example. By handling every exception and not throwing them as they are the dev could decide what to show in the browser. Even a simple try-catch block where the message is changed to something more secure would be enough if implemented everywhere.




  5.Sensitive Data Exposure

There aren’t much more to this than that passwords are stored in the database as clear text. Because of this every time a user registers or logs in the server will be handling clear text passwords. While it’s especially dangerous over the web it shouldn’t happen even internally in the server. Even if they would be hard to get access into storing sensitive data like this might lead in to trouble in the future when more advanced hacking methods are created . 

This can be fixed the same way than in flaw #1 which was to implement encryption. Wisest would be to use some proven encryption library that always encrypts every password before handling them.
 

