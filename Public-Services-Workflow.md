To avoid overloading of public servers the quarked-ddns uses following workflow each iteration:

1. Some public endpoint/api picked from the list randomly and the http request is sent
2. Response received and validated. If it is different from the current IP - another random public endpoint is used to verify it
3. If verifier endpoint confirms the change (returns the same IP) the change IP (AWS Route53 workflow) process is triggered
4. If IP returned by verifier does not confirm the change - the first endpoint is discarded (removed from the list)


There is also hardcoded limitation for how frequently quarked-ddns can hit the public service from the list, currently it is 3 minutes.
So, if you need really fast sync between your dynamic IP and Route53 DNS record - consider investing in Google WiFi.
