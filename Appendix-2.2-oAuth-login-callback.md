`def twitter_get_access_token(verifier, ro_key, ro_secret):`
`    oauth_token = OAuth1Session(client_key=consumer_key,`
`                                client_secret=consumer_secret,`
`                                resource_owner_key=ro_key,`
`                                resource_owner_secret=ro_secret)`
`    url = 'https://api.twitter.com/oauth/access_token'`
`    data = {"oauth_verifier": verifier}`
   
`    access_token_data = oauth_token.post(url, data=data)`
`    print(access_token_data.text)`
`    access_token_list = str.split(access_token_data.text, '&')`
`    return access_token_list`