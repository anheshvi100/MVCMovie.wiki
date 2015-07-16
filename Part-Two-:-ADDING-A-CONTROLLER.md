1. Explain the default route in an MVC application (CONTROLLER,ACTION,in an ID).Give an example controller name,action name,and a Parameter?

            When you run your application if you don't supply URL segments it will take you to default controller and action as specified in the default section. The first part of the url finds the controller class to execute and then the second part of url finds the action i.e the index method of the HelloWorldController to execute.
    
    For example :
    Controller name - HelloWorldController,
    action name -  index and 
    parameters -  name,id.
      
         
2.What are the default controller and action?
      
      The default controller is Home controller and the default action is index().

3.What are two different ways to reach action methods with two or more parameters?
  Describe how would you use each?

     Two ways to reach action methods with two or more parameters is by passing it through query strings and by
 passing parameters as route data.
 When we pass parameters through Query strings it automatically maps the named parameters from  the query string          in the address bar to parameters in your method
 When we pass parameters through route data, add a route to pass names and id  in parameters  as route data in the       url .In the App_Start\RouteConfig.cs  file, add the "Hello" route:




 