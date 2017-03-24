

var http = require("https");
var accessToken = null;	


	var options = {
	  host: 'versdiagnose.hacknext.de',
	  path: '/external/login/getlogintoken',
	  method: 'POST',
	  headers: {
		  'Content-Type': 'application/json',
	  }
	};

	

	var req = http.request(options, function(res) {
	  res.setEncoding('utf8');
	  res.on('data', function (body) {	  
		var bodyJson = JSON.parse(body);
		accessToken = bodyJson.token;
		console.log('token: ' + accessToken);
	  });
	});
	
	req.on('error', function(e) {
	  console.log('problem with request: ' + e.message);
	});
	
	
	// write data to request body
	req.write('{"user_name": "hacknext3", "password": "xoohusion"}');
	req.end();

