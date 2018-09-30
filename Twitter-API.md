### Twitter API Login Function for PHP
`public function twitterLogin(){`
	`try{`
		`$connection = new TwitterOAuth(CONSUMER_KEY, CONSUMER_SECRET);`
			
		`$request_token = $connection->oauth('oauth/request_token', array('oauth_callback' => "CALLBACK_URL"));`
			
		`if($connection->getLastHttpCode() == 200){				`
			`$url = $connection->url('oauth/authorize', array('oauth_token' => $request_token['oauth_token']));`
				
			`$twitter_url = $connection->url("oauth/authorize", ["oauth_token" => $request_token['oauth_token']]);`
			
			`return redirect()->to($twitter_url);`
		`}`
			
		`else`
			`die('Connection error!');`
	`}catch(TwitterOAuthException $e){`
		`die($e->getMessage());`
	`}`
`}`
### Twitter API Login Callback Function for PHP
`public function twitterLoginCallback(Request $request){`
	`if($request->has('oauth_token')){`
		`try{`
			`$connection = new TwitterOAuth(CONSUMER_KEY, CONSUMER_SECRET, $request->get('oauth_token'), $request->has('oauth_secret'));`

			`$access_token = $connection->oauth('oauth/access_token', ['oauth_token'=> $request->get('oauth_token'), 'oauth_verifier' => $request->get('oauth_verifier')]);`
				
			`$connection = new TwitterOAuth(CONSUMER_KEY, CONSUMER_SECRET, $access_token['oauth_token'], $access_token['oauth_token_secret']);`
				
			`$user_data = $connection->get('account/verify_credentials');`
				
			`return $user_data;`
		`}catch(TwitterOAuthException $e){`
			`die($e->getMessage());`
		`}`
	`}`
		
	`else`
		`die('Bad request!');`
`}`