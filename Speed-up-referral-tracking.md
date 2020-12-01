The tracking script in the app is designed to have no impact on the page loading times of your store. The script is loaded in an async manner and after your store is loaded.

This approach works well for ~99% of the stores. However, if you have a very _heavy_ website, which is loading tons of javascript, the customer may navigate away from the website before our tracking script gets loaded and the affiliate might miss the referrals

In such cases, it is recommended that you add a trimmed down version of the tracking script in the `head` section of your theme so the affiliate's referrals are not lost

```html
<script type="text/javascript">
function reftrackermini(){var n=["ref","aff","wpam_id","sub_id","click_id"];function t(t,n){if(t&&0!==t.length){var e=n||document.location.search;if(0<e.length){var o=e.substring(1).split("&").map(function(n){return n.split("=")}).find(function(n){return-1<t.indexOf(n[0].toLowerCase())});if(o)return o[1]}}}function a(n){for(var t=n+"=",e=decodeURIComponent(document.cookie).split(";"),o=0;o<e.length;o++){for(var i=e[o];" "==i.charAt(0);)i=i.substring(1);if(0==i.indexOf(t))return i.substring(t.length,i.length)}return""}var e,o=(e=t(n,document.location.search))||((e=t(n,document.location.hash))?e:-1<n.indexOf("hash")?document.location.hash&&document.location.hash.substr(1):null);console.log("got",o),o&&function(n,t){var e="; expires="+new Date((new Date).getTime()+2592e6).toUTCString()+";",o=location.host,i=o.split(".");if(1===i.length)document.cookie=n+"="+t+e+"; path=/";else{i.shift();var r="."+i.join(".");document.cookie=n+"="+t+e+"path=/; domain="+r,!a(n)!==t&&(r="."+o,document.cookie=n+"="+t+e+"path=/; domain="+r)}}("ref",o)}reftrackermini();
</script>
```