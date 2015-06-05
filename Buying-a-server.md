Buying the server
-------------

This is probably the hardest part.
You should look for a provider who accept Bitcoin and that has not strict practices on verifying customers identities.

One of the best resources for finding out such providers is:
> https://www.exoticvps.com/ 

On most providers you can't order via Tor with obviously fake credentials because all of them use MaxMind fraud prevention which will blacklist all orders done via Tor, VPN or anonymous proxies.

First of all install proxychains on your torified system. You can install it in Tails and debian based distributions with

 > sudo apt-get install proxychains

(on Whonix this step is not required)

Now, in order to place an order which seems legit to fraud prevention we need a clean ip from a residential connection. This is what Socks Proxies exist for so you should buy some at [Vip72](https://www.vip72.org) (or obviously any other provider). The demo cost 3$ and you can pay with Bitcoin via Tor.

After your payment has been verified you should be able to browse Socks Proxies by their Country/Region.

Select one and test it via proxychains. Proxychains is useful because, as the name says, it can chain proxy, so you can connect to the specified set of proxy you want via tor.

Here's the default configuration:
```
[ProxyList]
# add proxy here ...
# meanwile
# defaults set to "tor"
socks4 	127.0.0.1 9050
```

Now add the selected proxy to the conf:
 > sudo nano /etc/proxychains.conf

```
[ProxyList]
# add proxy here ...
# meanwile
# defaults set to "tor"
socks4 	127.0.0.1 9050
socks5 <ip addr> <port>
```

Now open a browser using proxychains:
 > proxychains chromium

or

 > proxychains firefox 

Keep in mind that this should not be done with tor-browser because it's iser agents and other specifics are detected by the anti fraud system.

If the socks proxy is working you should be able to browse the internet. If nothing loads, just get another socks and change the proxychains configuration.

Now go to http://www.fakenamegenerator.com/ and get something which will match your proxy and seems to be believable.

Choose your provider and try to order depending on which location you prefer and how much money you wish to spend.
Keep in mind that this tutorial is aimed to full system, so if you are not ordering a dedicated server but a VPS you should select a full virtualized one (KVM, vmware, XEN-HVM). Unless you're expecting a huge load, 512MB of RAM and 10GB oh storage should be enough.

Your provider will send you an email with information to access to you control panel from where you will be able to install the operating system.
This tutorial is specifically for Debian 7 x64 (x86 is ok too), but if you know what you are doing you can obviously choose whatever you want.