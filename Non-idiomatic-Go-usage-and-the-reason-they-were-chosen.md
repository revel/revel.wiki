## Non idiomatic Go usage and the reason they were chosen.

This list of items are not ideal implementations of Go, however are used within Revel to achieve the goal of removing the amount of boilerplate code that needs to be done.

* Routing
Routing in a web application is repetitive code that is easy to mistype if you copy and paste. This ties in with the controller endpoints so implementing this in a text file means that, 
  - Revel must generate source code to define the list of controller endpoints
This is very not idiomatic and we realize this but given the amount of repetitive work that this is and how easy it is to miss a path we need to do this.

* Controller.Render 
This function is a kind of cheat but it performs the magic by using the runtime API to detect which template to use to render the page. The function looks at the runtime.Caller and gets the linenumber that it is on, then it compares it to the stored MethodNames map (that was generated for routing) to fetch the stored arguments for that method (also added when routing was done). In general this was something that leverages the 

This can be also implemented using the two step approach here
  - Set c.ViewArgs to the arguments 
  - Now call the RenderTemplate by building the following line
 c.RenderTemplate(c.Name + "/" + c.MethodType.Name + "." + c.Request.Format)
