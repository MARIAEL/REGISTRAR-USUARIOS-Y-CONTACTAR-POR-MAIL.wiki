### factories.js  

Añadir los siguientes scripts a los que ya tenemos.  

```
registeruser: function(data){ 
   return $http.post( webService + "registeruser/", {'data':data} ).then(function(response){
	return response.data;
  });
},
sendEmail: function(data){ 
   return $http.post( webService + "sendemail/", {'data':data} ).then(function(response){
	return response.data;
   });
},
```  

### Hanna code registeruser.php  

Creamos este hanna code en ProcessWire  
(Recordar que hay que crear su correspondiente hijo en web-service)  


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

### Hanna code sendemail.php  

Y también este hanna code en ProcessWire  
```
<?php

	header("Content-type: application/json");
	//////////////////////////////////////////////////////////////
	// 					Get post Data
	//////////////////////////////////////////////////////////////

	$request = file_get_contents('php://input');
	$data = json_decode($request,true);
	
	
		$to = $data["to"];
		$subject = $data["subject"];
		$messsage = $data["messsage"];

		//  coje el usuario de la configuración de WireMailSmtp
		$data = wire('modules')->getModuleConfigData('WireMailSmtp');
		$me = $data["smtp_user"];
		
		$mail = wireMail();
		if($mail->className != 'WireMailSmtp') {
		    echo "Debes instalar el módulo WireMailSmtp. Encontrado: {$mail->className}";
		    return;
		}

		$mail->from($me)->to($to); 
		$mail->subject( $subject ); 
		$mail->bodyHTML($message);

		if( $mail->send() ) { echo $me. " ha enviado email sent to ".$to; return; }
		else { echo "fallo no se ha podido enviar"; return; }

```

### uso  

En el archivo en que lo vayamos a utilizar, p.e. contacto.php  

```
<script>

    app.controller('RegistroCtrl', function ($scope, pw) {

    	$scope.registra=function(){
	    	pw.registeruser({ 'name':$scope.name, 'email':$scope.email, 'email2':$scope.email2, 'password':$scope.password})
	    	.then(function(data){
	    		$scope.name='';
	    		$scope.email='';
	    		$scope.email2='';
	    		$scope.password='';
	    		// MENSAJE DE REGISTRADO CON EXITO
	    		pw.sendEmail({'to':$scope.email, 'subject':'Registrado en nuestra empresa','message':'<p>Te has suscrito</p>'})
	    		.then(function(data){})
	    	})    		
    	}


    });

</script>
```

### formulario  

Ejemplo de formulario en html que hemos de poner en el archivo donde lo vayamos a utitlizar.   

```
<input type="text" class="form-control" ng-model="name" placeholder="Nombre" required="">
```
```
<input type="email" ng-model="email2" placeholder="Email" style="display:none">
```

```
<input type="password" placeholder="Password">
```
```
<button type="submit"  ng-click="registra()">Regístrame</button>
```  

Revisar que el ng-model y ng-click sean correctos.  
