`def twitter_get_access_token(verifier, ro_key, ro_secret):`<br>
`    oauth_token = OAuth1Session(client_key=consumer_key,`<br>
`                                client_secret=consumer_secret,`<br>
`                                resource_owner_key=ro_key,`<br>
`                                resource_owner_secret=ro_secret)`<br>
`    url = 'https://api.twitter.com/oauth/access_token'`<br>
`    data = {"oauth_verifier": verifier}`<br>
   
`    access_token_data = oauth_token.post(url, data=data)`<br>
`    print(access_token_data.text)`<br>
`    access_token_list = str.split(access_token_data.text, '&')`<br>
`    return access_token_list`