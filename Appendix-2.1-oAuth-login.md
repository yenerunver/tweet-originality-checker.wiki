`def oauth_req(url, key, secret, http_method="GET", post_body=””, http_headers=None):`<br>
`    consumer = oauth2.Consumer(key=CONSUMER_KEY, secret=CONSUMER_SECRET)`<br>
`    token = oauth2.Token(key=key, secret=secret)`<br>
`    client = oauth2.Client(consumer, token)`<br>
`    resp, content = client.request( url, method=http_method, body=post_body, headers=http_headers )`<br>
`    return content`<br>

`home_timeline = oauth_req( 'https://api.twitter.com/1.1/statuses/home_timeline.json', 'abcdefg', 'hijklmnop' )`