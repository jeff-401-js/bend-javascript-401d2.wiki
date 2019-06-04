**Wiki Definition:** Middleware is computer software that provides services to software applications beyond those available from the operating system. It can be described as "software glue".[1]

Middleware makes it easier for software developers to implement communication and input/output, so they can focus on the specific purpose of their application.

**Reading Definition:** Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

**Order of Middleware Calls**
One of the most important things about middleware in Express is the order in which they are written/included in your file; the order in which they are executed, given that the route matches also needs to be considered.

**Middleware Diagram**

![](https://www.tutorialspoint.com/expressjs/images/middleware_desc.jpg)

**Most Common Third Party Middleware** --still plenty of others out there as well

**express-session**
It creates a session middleware with the given options. We will discuss its usage in the Sessions section.

**body-parser**
This is used to parse the body of requests which have payloads attached to them. To mount body parser, we need to install it using npm install --save body-parser and to mount it, include the following lines in your index.js −

**cookie-parser**
It parses Cookie header and populate req.cookies with an object keyed by cookie names. To mount cookie parser, we need to install it using npm install --save cookie-parser and to mount it, include the following lines in your index.js −