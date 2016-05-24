### factories.js  

```
registeruser: function(data){ 
   return $http.post( webService + "registeruser/", {'data':data} ).then(function(response){
	return response.data;
  });
},
```  

### Hanna code registeruser.php  

```
<?php

	header("Content-type: application/json");
	//////////////////////////////////////////////////////////////
	// 					Get post Data
	//////////////////////////////////////////////////////////////

	$request = file_get_contents('php://input');
	$data = json_decode($request,true);
	
	

		$name = $data["name"];
		$email = $data["email"];
		$email2 = $data["email2"];
		$password = $data["password"];
		$password2 = $data["password"];

		/**
		 * Check for spam and last 2 lines to the code
		 */
		if (trim($email2) != '') return 'spam';
		// <input type="text" name="email2" id="email2">
		// <style type="text/css">#email2 { display: none; }</style>		

		// el usuario ya existe
		if(wire('users')->get("email=$email")->id || wire('users')->get("name=$name")->id) { 
			return "El usuario ya existe"; 
		}	

		// las constraseña no coinciden
		if($password!=$password2)
            return '<div class="alert alert-danger"><i class="fa fa-frown-o"></i> <strong>Las contraseñas</strong> no coinciden</div>';
		// 
		$pass = $password;
		$u = new User();

		// $u->$first_name = $sanitizer->text($input->post->first_name);
		// $u->$last_name = $sanitizer->text($input->post->last_name);
		$u->name= wire('sanitizer')->username($name); 
		$u->email = wire('sanitizer')->email($email);
		$u->pass = $pass;
		$u->addRole("guest");
		// $u->addRole("registrado");
		$u->language = wire('languages')->get("default");
		$u->save();  

```  

