## Supported Proxy Clients

* **Socks5**  - represents client for [Socks5](https://en.wikipedia.org/wiki/SOCKS#SOCKS5) proxy server
* **Socks4**  - represents client for [Socks4](https://en.wikipedia.org/wiki/SOCKS#SOCKS4) proxy server
* **Socks4a** - represents client for [Socks4a](https://en.wikipedia.org/wiki/SOCKS#SOCKS4a) proxy server

All proxy clients implements interface IProxy

## More Examples

```C#
// You can parse proxy settings
ProxySettings proxySettings;
var isSuccess = ProxySettings.TryParse("127.0.0.1:1080:username:password", out proxySettings);

// Setup additional parameters 
proxySettings.SetConnectTimeout(3000)
             .SetReadWriteTimout(10000);
    
if(isSuccess)
{
  // Create an ProxyClientHandler object with Socks 4 proxy type and set to use proxy settings
  var handler = new ProxyClientHandler<Socks4>(proxySettings);

  // Create an HttpClient object
  HttpClient client = new HttpClient(handler);

  // Call asynchronous network methods in a try/catch block to handle exceptions
  try	
  {
    HttpResponseMessage response = await client.GetAsync("http://www.example.com/");

    response.EnsureSuccessStatusCode();

    string responseBody = await response.Content.ReadAsStringAsync();
    Console.WriteLine(responseBody);
  }  
  catch(HttpRequestException e)
  {
    Console.WriteLine("\nException Caught!");	
    Console.WriteLine("Message :{0} ",e.Message);
  }

  // Need to call dispose on the HttpClient and ProxyClientHandler objects 
  // when done using them, so the app doesn't leak resources
  handler.Dispose(true);
  client.Dispose(true);
}
```
