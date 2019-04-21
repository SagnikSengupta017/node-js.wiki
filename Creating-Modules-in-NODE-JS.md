**In server.js page:**
var http=require("http"); 
//here http built in module which is provided by node js is included in code and http is the reference variable 
var module=require("./DBModule")
**//Here DBModule is the custom module created by user and it has included in the server page and it will return the exports object and reference of this export object is stored in  the reference variable module and we can now access the different functions of the index.js file of DBModule**
var server=http.createServer(function(request,response)
{
    //response is used to send response to the client
    var result=module.authenticateUser("admin","admin");
    **//here we are using the authenticateUSer function of index,js file of DBModule**
    response.writeHead(200,{"Content-Type":"text/html"});
    response.write("<html><body><h1 >Hello ! Welcome to NODE JS</h1><br><br><h3>"+result+"</h3></body></html>");
    response.end();
});
server.listen(3000);//used to give the port number
console.log("node js server");
console.log(result1);

**In index.js file**
**//Here we are attaching each and every reusable function to the exports object**
exports.authenticateUser=function(userName,password)
{
if(username=="admin" && password=="admin")
        return "Valid User";
    else
        return "Invalid User";
}


