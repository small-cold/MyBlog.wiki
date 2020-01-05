

```
var url = pm.request.url
if(url.host.join(".") === "xxx.com" && url.path.length> 0 && url.path[0] === '/uri1'){
    var requstBody = JSON.parse(pm.request.body.raw)
    console.log("requstBody=", requstBody)
    var paramObj = {};
    for(var key in requstBody){ 
        var val = requstBody[key];
        console.log("key=", key, " val=", val)
        if(typeof val == 'object'){
            paramObj[key] = JSON.stringify(val);
        }else{
            paramObj[key] = val;
        }
        
    }
    // for (var i in pm.request) {
        
    //          console.log("request对象方法: ", i, "=", pm.request[i])
         
    //  }
    //  for (var i in pm.request.body) {
    //     //  if (pm.request.body.hasOwnProperty(i) && typeof pm.request.body[i] == "function") {
    //          console.log("body对象方法: ", i, "=", pm.request.body[i])
    //     //  }
    //  }
    console.log("paramObj=", paramObj);
    console.log("body1=", pm.request.body)
    var newRaw = {
        mode: "raw",
        raw: JSON.stringify(paramObj),
        options: {raw: {language: "json"}}
    }
    // 不能修改 requestBody
    pm.request.body.update(newRaw)
    // pm.request.body.raw = JSON.stringify(paramObj)
    // pm.request.body.options.raw = JSON.stringify(paramObj)
    // pm.request.body.options.mode =  "raw"
    // pm.request.body.options.options = {
    //     raw : { language: "json"}
    // }
    console.log("body2=", pm.request.body)
}

```