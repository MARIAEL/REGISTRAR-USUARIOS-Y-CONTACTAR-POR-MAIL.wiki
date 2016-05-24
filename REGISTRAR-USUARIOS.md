### factories.js  

```
registeruser: function(data){ 
   return $http.post( webService + "registeruser/", {'data':data} ).then(function(response){
	return response.data;
  });
},
```