`public function twitterLogin(){
	try{
		$connection = new TwitterOAuth(CONSUMER_KEY, CONSUMER_SECRET);
			
		$request_token = $connection->oauth('oauth/request_token', array('oauth_callback' => "CALLBACK_URL"));
			
		if($connection->getLastHttpCode() == 200){
				Log::info('Twitter bağlantısı başarılı.', ['ip_address' => $_SERVER['REMOTE_ADDR'], 'oauth_token' => $request_token['oauth_token'], 'oauth_token_secret' => $request_token['oauth_token_secret']]);
				
				session(['token' => $request_token['oauth_token'], 'token_secret' => $request_token['oauth_token_secret']]);
				
				$url = $connection->url('oauth/authorize', array('oauth_token' => $request_token['oauth_token']));
				
				$twitter_url = $connection->url("oauth/authorize", ["oauth_token" => $request_token['oauth_token']]);
			
				return redirect()->to($twitter_url);
			}
			
			else
				die('Bağlantı kurulamadı, tekrar deneyiniz.');
		}catch(TwitterOAuthException $e){
			return redirect()->to('/')->withErrors(['Twitter API cevap vermiyor ('.$e->getMessage().'). Lütfen daha sonra tekrar deneyiniz!']);
		}
	}
	
	public function twitterLoginCallback(Request $request){
		if($request->has('oauth_token') && session('token') == $request->get('oauth_token')){
			try{
				$connection = new TwitterOAuth($this->twitterConsumerKey, $this->twitterConsumerSecret, session('token') , session('token_secret'));

				$access_token = $connection->oauth('oauth/access_token', ['oauth_token'=> $request->get('oauth_token'), 'oauth_verifier' => $request->get('oauth_verifier')]);
				
				Log::info('Twitter onayı alındı.', ['ip_address' => $_SERVER['REMOTE_ADDR'], 'user_token' => $access_token['oauth_token'], 'user_token_secret' => $access_token['oauth_token_secret']]);
				
				session(['user_token' => $access_token['oauth_token'], 'user_token_secret' => $access_token['oauth_token_secret']]);
				
				$connection = new TwitterOAuth($this->twitterConsumerKey, $this->twitterConsumerSecret, session('user_token') , session('user_token_secret'));
				
				$user_data = $connection->get('account/verify_credentials');
				
				if(User::where('uid', $user_data->id)->exists()){
					$user = User::where('uid', $user_data->id)->first();
					
					$user->update([
						'name'				=> ($user_data->name) ? $user_data->name : '',
						'screen_name'		=> ($user_data->screen_name) ? $user_data->screen_name : '',
						'profile_image_url'	=> ($user_data->profile_image_url) ? $user_data->profile_image_url : '',
						'last_ip'			=> $_SERVER['REMOTE_ADDR']
					]);
				}
				
				else{
					$user = User::create([
						'uid'				=> ($user_data->id) ? $user_data->id : '',
						'name'				=> ($user_data->name) ? $user_data->name : '',
						'screen_name'		=> ($user_data->screen_name) ? $user_data->screen_name : '',
						'profile_image_url'	=> ($user_data->profile_image_url) ? $user_data->profile_image_url : '',
						'last_ip'			=> $_SERVER['REMOTE_ADDR']
					]);
				}
				
				Auth::login($user);
				
				Log::info('Kullanıcı girişi başarılı.', ['name' => $user->name, 'screen_name' => $user->screen_name]);
				
				return redirect()->to('home')->with('status', 'Hoşgeldin '.$user->name.'!');
			}catch(TwitterOAuthException $e){
				return redirect()->to('/')->withErrors(['Twitter API cevap vermiyor ('.$e->getMessage().'). Lütfen daha sonra tekrar deneyiniz!']);
			}
		}
		
		else
			return redirect()->to('/login');
	}
`