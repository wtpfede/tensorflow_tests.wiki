1. Go to [the network tab in your console](https://console.cloud.google.com/networking/networks)
2. Choose 'Firewall Rules'
3. Choose 'Create firewall rule'
4. Find your external IP (by searching for 'myIP' in google or using ipconfig in your console). 
5. Add this IP under 'source IP ranges'. If your corporate network uses different subnet masks you can of course use the wildcard operator (*).
6 under 'allowed protocol and ports' add tcp:PORT where PORT is the port your machine is currently using. For example, if you started a jupiter notebook on 0.0.0.0:8888, the port would be 8888 and you would input tcp:8888
