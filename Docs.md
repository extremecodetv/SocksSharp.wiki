
# SocksSharp


## Proxy.IProxy

Provides an interface for proxy client


### M:SocksSharp.CreateConnection(destinationHost, destinationPort, tcpClient)

Create connection to destination host via proxy server.

| Name | Description |
| ---- | ----------- |
| destinationHost | *System.String*<br>Host |
| destinationPort | *System.Int32*<br>Port |
| tcpClient | *System.Net.Sockets.TcpClient*<br>Connection with proxy server. |


#### Returns

Connection to destination host


### .Settings

Gets or sets proxy settings


## Proxy.IProxyClient`1

Provides an interface for


### M:SocksSharp.GetDestinationStream(System.String,System.Int32)

Create connection via proxy to destination host


#### Returns

Destination 


### .Settings

Gets or sets proxy settings for client


## Proxy.IProxySettings

Provides an interface for proxy settings


### .ConnectTimeout

Gets or sets the amount of time a will wait to connect to the proxy server


### .Credentials

Gets or sets the credentials to submit to the proxy server for authentication.


### .Host

Gets or sets a value of host or IP address for the proxy server


### .Port

Gets or sets a value of Port for the proxy server


### .ReadWriteTimeOut

Gets or sets the amount of time a will wait for read or wait data from the proxy server


## Proxy.IProxySettingsFluent

Provides an interface for fluent proxy settings


### M:SocksSharp.SetConnectionTimeout(connectionTimeout)

Gets or sets the amount of time a will wait for read or wait data from the proxy server

| Name | Description |
| ---- | ----------- |
| connectionTimeout | *System.Int32*<br>Connection timeout |


#### Returns




### M:SocksSharp.SetCredential(credential)

Sets the credentials to submit to the proxy server for authentication

| Name | Description |
| ---- | ----------- |
| credential | *System.Net.NetworkCredential*<br>Credential |


#### Returns




### M:SocksSharp.SetCredential(username, password)

Sets the credentials to submit to the proxy server for authentication

| Name | Description |
| ---- | ----------- |
| username | *System.String*<br>Username |
| password | *System.String*<br>Password |


#### Returns




### M:SocksSharp.SetHost(host)

Sets a value of host or IP address for the proxy server

| Name | Description |
| ---- | ----------- |
| host | *System.String*<br>Host |


#### Returns




### M:SocksSharp.SetPort(port)

Sets a value of Port for the proxy server

| Name | Description |
| ---- | ----------- |
| port | *System.Int32*<br>Port |


#### Returns




### M:SocksSharp.SetReadWriteTimeout(readwriteTimeout)

Sets the amount of time a will wait to connect to the proxy server

| Name | Description |
| ---- | ----------- |
| readwriteTimeout | *System.Int32*<br>Read/Write timeout |


#### Returns




## Proxy.ProxyClient`1

Represents Proxy Client to


### M:SocksSharp.#ctor

Initialize a new instance of the with proxy handler


### M:SocksSharp.GetDestinationStream(System.String,System.Int32)

Create connection via proxy to destination host


#### Returns

Destination 

*System.InvalidOperationException:*  Value of equals or empty. -or- Value of less than 1 or greater than 65535. -or- Value of length greater than 255. -or- Value of length greater than 255. 


### .Settings

Gets or sets proxy settings for client


## Proxy.ProxyException

Represents errors that occur during proxy execution.


### M:SocksSharp.#ctor(message, innerException)

Initializes a new instance of the with a specified error message and a reference to the inner exception that is the cause of this exception.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>The error message that explains the reason for the exception. |
| innerException | *System.Exception*<br>The exception that is the cause of the current exception, or a reference. |

## Proxy.ProxySettings

Represents the settings for


### .ConnectTimeout

Gets or sets the amount of time a will wait to connect to the proxy server


### .Credentials

Gets or sets the credentials to submit to the proxy server for authentication.


### .Host

Gets or sets a value of host or IP address for the proxy server


### .Port

Gets or sets a value of Port for the proxy server


### .ReadWriteTimeOut

Gets or sets the amount of time a will wait for read or wait data from the proxy server


### M:SocksSharp.SetConnectionTimeout(connectionTimeout)

Gets or sets the amount of time a will wait for read or wait data from the proxy server

| Name | Description |
| ---- | ----------- |
| connectionTimeout | *System.Int32*<br>Connection timeout |


#### Returns




### M:SocksSharp.SetCredential(credential)

Sets the credentials to submit to the proxy server for authentication

| Name | Description |
| ---- | ----------- |
| credential | *System.Net.NetworkCredential*<br>Credential |


#### Returns




### M:SocksSharp.SetCredential(username, password)

Sets the credentials to submit to the proxy server for authentication

| Name | Description |
| ---- | ----------- |
| username | *System.String*<br>Username |
| password | *System.String*<br>Password |


#### Returns




### M:SocksSharp.SetHost(host)

Sets a value of host or IP address for the proxy server

| Name | Description |
| ---- | ----------- |
| host | *System.String*<br>Host |


#### Returns




### M:SocksSharp.SetPort(port)

Sets a value of Port for the proxy server

| Name | Description |
| ---- | ----------- |
| port | *System.Int32*<br>Port |


#### Returns




### M:SocksSharp.SetReadWriteTimeout(readwriteTimeout)

Sets the amount of time a will wait to connect to the proxy server

| Name | Description |
| ---- | ----------- |
| readwriteTimeout | *System.Int32*<br>Read/Write timeout |


#### Returns




### M:SocksSharp.TryParse(proxy, proxySettings)

Converts the string representation of a . A return value indicates whether the conversion succeeded.

| Name | Description |
| ---- | ----------- |
| proxy | *System.String*<br>A string containing proxy settings |
| proxySettings | *SocksSharp.Proxy.ProxySettings@*<br>When this method returns, contains the instance of the value equivalent of the number contained in proxy, if the conversion succeeded, or if the conversion failed. |


#### Returns

 if s was converted successfully; otherwise, .


#### Remarks

String must be in one of this format host:port - or - host:port:username - or - host:port:username:password 


### M:SocksSharp.Proxy.Socks4.CreateConnection(destinationHost, destinationPort, tcpClient)

Create connection to destination host via proxy server.

| Name | Description |
| ---- | ----------- |
| destinationHost | *System.String*<br>Host |
| destinationPort | *System.Int32*<br>Port |
| tcpClient | *System.Net.Sockets.TcpClient*<br>Connection with proxy server. |


#### Returns

Connection to destination host

*System.ArgumentException:* Value of is or empty.

*System.ArgumentOutOfRangeException:* Value of less than 1 or greater than 65535.

*Proxy.ProxyException:* Error while working with proxy.


### M:SocksSharp.Proxy.Socks5.CreateConnection(destinationHost, destinationPort, tcpClient)

Create connection to destination host via proxy server.

| Name | Description |
| ---- | ----------- |
| destinationHost | *System.String*<br>Host |
| destinationPort | *System.Int32*<br>Port |
| tcpClient | *System.Net.Sockets.TcpClient*<br>Connection with proxy server. |


#### Returns

Connection to destination host

*System.ArgumentException:* Value of is or empty.

*System.ArgumentOutOfRangeException:* Value of less than 1 or greater than 65535.

*Proxy.ProxyException:* Error while working with proxy.


## ProxyClientHandler`1

Represents with to provide the support for proxy type


### M:SocksSharp.#ctor(proxySettings)

Initializes a new instance of the with settings

| Name | Description |
| ---- | ----------- |
| proxySettings | *SocksSharp.Proxy.ProxySettings*<br>Proxy settings |

*System.ArgumentNullException:*  Value of is 


### .AllowAutoRedirect

Gets a value that indicates whether the handler should follow redirection responses.


### .AutomaticDecompression

Gets the type of decompression method used by the handler for automatic decompression of the HTTP content response.


#### Remarks

 Support GZip and Deflate encoding automatically 


### .CookieContainer

Gets or sets the cookie container used to store server cookies by the handler.


### .Proxy

Gets a current ProxyClient


### M:SocksSharp.SendAsync(request, cancellationToken)

Creates an instance of HttpResponseMessage based on the information provided in the HttpRequestMessage as an operation that will not block.

| Name | Description |
| ---- | ----------- |
| request | *System.Net.Http.HttpRequestMessage*<br>The HTTP request message. |
| cancellationToken | *System.Threading.CancellationToken*<br>A cancellation token to cancel the operation. |


#### Returns




### .ServerCertificateCustomValidationCallback

Gets or sets delegate to verifies the remote Secure Sockets Layer (SSL) certificate used for authentication.


### .SupportsProxy

Gets a value that indicates whether the handler supports proxy settings.


### .SupportsRedirectConfiguration

Gets a value that indicates whether the handler supports configuration settings for the


### .UseCookies

Gets or sets a value that indicates whether the handler uses the CookieContainer property to store server cookies and uses these cookies when sending requests.


### .UseProxy

Gets a value that indicates whether the handler uses a proxy for requests.

