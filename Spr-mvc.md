https://start.spring.io/
- Spring framework provides flexibility to configure beans in multiple ways such as XML, Annotations, and JavaConfig
- Spring Integration: An implementation of Enterprise Integration Patterns to facilitate integration with other enterprise applications using lightweight messaging and declarative adapters.
- Spring Batch: Provides powerful batch processing framework


- The MVC pattern results in separating the different aspects of the application (input logic, business logic, and UI logic), 
	while providing a loose coupling between model
+ advantages over other MVC frameworks e.g.
	- clear separation of roles - controller, validator, dispatcher servlet , view resolver etc.
	- straightforward configuration as JavaBeans
	- reusable business code

+ Front Controller
	- handles all request for a web application

+ Dispatcher Servlet 
	- a central servlet ; handles all the HTTP requests and responses.
	- it is completely integrated with Spring IOC and allows to use all features of Spring.
	- DispatcherServlet loads its configuration file using <servlet_name>-servlet.xml
	- DS is a front controller in Spring MVC, it intercepts all requests and then dispatches/forwards requests to an appropriate controller.
	
+ ContextLoaderListener
	- reads spring configuration file and loads the bean defined in that config.
	
- REST : Representative State Transfer		