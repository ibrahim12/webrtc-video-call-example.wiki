https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Session_lifetime

>> 
In order to exchange signaling information, you can choose to send JSON objects back and forth over a WebSocket connection, or you could use XMPP or SIP over an appropriate channel, or you could use XMLHttpRequest over HTTPS with polling, or any other combination of technologies you can come up with. You could even use email as the signaling channel.

>> 
It’s also worth noting that the channel for performing signaling doesn’t even need to be over the network. One peer can output a data object that can be printed out, physically carried (on foot or by carrier pigeon) to another device, entered into that device, and a response then output by that device to be returned on foot, and so forth, until the WebRTC peer connection is open. It'd be very high latency but it could be done.


https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity

https://muaz-khan.blogspot.com/2014/05/webrtc-tips-tricks.html

https://www.w3.org/TR/webrtc/images/ladder-2party-simple.svg

https://github.com/ging/licode/tree/master/erizo

http://mediasoup.org/

https://janus.conf.meetecho.com/

https://kaazing.com/doc/5.0/integration-webrtc/p_integrate_webrtc/index.html