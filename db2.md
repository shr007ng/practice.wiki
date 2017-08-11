IBM DB2 - SSL Connection

- Secure Sockets Layer (SSL) is used to encrypt data transfer between DB2 Server instance and a client application. 

The following steps should be completed to setup SSL connections:

1.Install the Global Security Kit
2.Configure your system environment variables
3.Create the server keystore and certificate
4.Configure the DB2 environment
5.Start and stop DB2
6.Configure the client
7.Execute a test case


Basic Steps for establishing a connection :


1.) Load the JDBC driver by invoking the Class.forName method

Class.forName("com.ibm.db2.jcc.DB2Driver"); 

2) Establishing Connection

Connection con = DriverManager.getConnection(connectionUrl);


Different drivers (jars) :

DB2® for z/OS® supports the IBM Data Server Driver for JDBC and SQLJ, which combines type 2 and type 4 JDBC implementations. The driver is packaged in the following way:
- db2jcc.jar and sqlj.zip for JDBC 3.0 and earlier support
- db2jcc4.jar and sqlj4.zip for JDBC 4.0 or later, and JDBC 3.0 or earlier support