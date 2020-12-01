Adds a simply select field with a list of affiliates for your customers to choose from and credit the sale to. You can add this anywhere in your store theme file. Make sure you replace the `token` with the `x-goaffpro-public-token`. You can get this token from `Settings` -> `Advanced Settings` -> `API Keys` section of the app.

You can style the `goaffpro-picker` select field any way you like

```html
<!-- goaffpro picker display -->
<select id="goaffpro-picker"></select>

<!-- goaffpro picker script -->
<script type="text/javascript">
// goaffpro picker config
window.GoaffproAffiliatePicker = {
 token:'replace-this-with-public-token'
}

!function(e){var o={};function t(n){if(o[n])return o[n].exports;var r=o[n]={i:n,l:!1,exports:{}};return e[n].call(r.exports,r,r.exports,t),r.l=!0,r.exports}t.m=e,t.c=o,t.d=function(e,o,n){t.o(e,o)||Object.defineProperty(e,o,{enumerable:!0,get:n})},t.r=function(e){"undefined"!=typeof Symbol&&Symbol.toStringTag&&Object.defineProperty(e,Symbol.toStringTag,{value:"Module"}),Object.defineProperty(e,"__esModule",{value:!0})},t.t=function(e,o){if(1&o&&(e=t(e)),8&o)return e;if(4&o&&"object"==typeof e&&e&&e.__esModule)return e;var n=Object.create(null);if(t.r(n),Object.defineProperty(n,"default",{enumerable:!0,value:e}),2&o&&"string"!=typeof e)for(var r in e)t.d(n,r,function(o){return e[o]}.bind(null,r));return n},t.n=function(e){var o=e&&e.__esModule?function(){return e.default}:function(){return e};return t.d(o,"a",o),o},t.o=function(e,o){return Object.prototype.hasOwnProperty.call(e,o)},t.p="",t(t.s=0)}([function(e,o,t){e.exports=t(1)},function(e,o,t){const n=t(2);!async function(){const e=document.querySelector("#goaffpro-picker");if(e.onchange=function(e){var o=e.target.value;"undefined"!=typeof setCookie?setCookie("ref",o):n.setCookie("ref",o)},!e.hasChildNodes()&&"undefined"!=typeof GoaffproAffiliatePicker&&GoaffproAffiliatePicker.token){const{affiliates:o}=await fetch("https://api.goaffpro.com/v1/sdk/affiliates",{headers:{"x-goaffpro-public-token":GoaffproAffiliatePicker.token}}).then(e=>e.json()),t=document.createElement("option");t.value="",t.innerText="",e.appendChild(t);for(const t of o){const o=document.createElement("option");o.value=t.ref_code,o.innerText=t.name,e.appendChild(o)}}e.value=n.getCookie("ref")}()},function(e,o){function t(e){for(var o=e+"=",t=decodeURIComponent(document.cookie).split(";"),n=0;n<t.length;n++){for(var r=t[n];" "==r.charAt(0);)r=r.substring(1);if(0==r.indexOf(o))return r.substring(o.length,r.length)}return""}e.exports={getCookie:t,setCookie:function(e,o){var n=window.__goaffpro&&window.__goaffpro.cookie_duration>-1?window.__goaffpro.cookie_duration:604800,r="";n&&(r="; expires="+new Date((new Date).getTime()+1e3*n).toUTCString()+";");var i=location.host,f=i.split(".");if(1===f.length)document.cookie=e+"="+o+r+"; path=/";else{f.shift();var a="."+f.join(".");document.cookie=e+"="+o+r+"path=/; domain="+a,!t(e)!==o&&(a="."+i,document.cookie=e+"="+o+r+"path=/; domain="+a)}},deleteCookie:function(e){document.cookie=e+"=; path=/; Expires=Thu, 01 Jan 1970 00:00:01 GMT;"}}}]);
</script>
```

If you have a few affiliates and want to create a _static_ picker (i.e. the manually set the affiliates in the selector). Then add the `option` inside the `select` field with affiliate's `referral code` as value. You don't need to add the picker config in this case

eg.
```html
<!-- goaffpro picker display -->
<select id="goaffpro-picker">
 <option value="jdoe">John doe</option>
 <option value="jane">Jane doe</option>
 <option value="referralcode">Affiliate's name or anything here</option>
</select>
<!-- goaffpro picker script -->
<script type="text/javascript">!function(e){var o={};function t(n){if(o[n])return o[n].exports;var r=o[n]={i:n,l:!1,exports:{}};return e[n].call(r.exports,r,r.exports,t),r.l=!0,r.exports}t.m=e,t.c=o,t.d=function(e,o,n){t.o(e,o)||Object.defineProperty(e,o,{enumerable:!0,get:n})},t.r=function(e){"undefined"!=typeof Symbol&&Symbol.toStringTag&&Object.defineProperty(e,Symbol.toStringTag,{value:"Module"}),Object.defineProperty(e,"__esModule",{value:!0})},t.t=function(e,o){if(1&o&&(e=t(e)),8&o)return e;if(4&o&&"object"==typeof e&&e&&e.__esModule)return e;var n=Object.create(null);if(t.r(n),Object.defineProperty(n,"default",{enumerable:!0,value:e}),2&o&&"string"!=typeof e)for(var r in e)t.d(n,r,function(o){return e[o]}.bind(null,r));return n},t.n=function(e){var o=e&&e.__esModule?function(){return e.default}:function(){return e};return t.d(o,"a",o),o},t.o=function(e,o){return Object.prototype.hasOwnProperty.call(e,o)},t.p="",t(t.s=0)}([function(e,o,t){e.exports=t(1)},function(e,o,t){const n=t(2);!async function(){const e=document.querySelector("#goaffpro-picker");if(e.onchange=function(e){var o=e.target.value;"undefined"!=typeof setCookie?setCookie("ref",o):n.setCookie("ref",o)},!e.hasChildNodes()&&"undefined"!=typeof GoaffproAffiliatePicker&&GoaffproAffiliatePicker.token){const{affiliates:o}=await fetch("https://api.goaffpro.com/v1/sdk/affiliates",{headers:{"x-goaffpro-public-token":GoaffproAffiliatePicker.token}}).then(e=>e.json()),t=document.createElement("option");t.value="",t.innerText="",e.appendChild(t);for(const t of o){const o=document.createElement("option");o.value=t.ref_code,o.innerText=t.name,e.appendChild(o)}}e.value=n.getCookie("ref")}()},function(e,o){function t(e){for(var o=e+"=",t=decodeURIComponent(document.cookie).split(";"),n=0;n<t.length;n++){for(var r=t[n];" "==r.charAt(0);)r=r.substring(1);if(0==r.indexOf(o))return r.substring(o.length,r.length)}return""}e.exports={getCookie:t,setCookie:function(e,o){var n=window.__goaffpro&&window.__goaffpro.cookie_duration>-1?window.__goaffpro.cookie_duration:604800,r="";n&&(r="; expires="+new Date((new Date).getTime()+1e3*n).toUTCString()+";");var i=location.host,f=i.split(".");if(1===f.length)document.cookie=e+"="+o+r+"; path=/";else{f.shift();var a="."+f.join(".");document.cookie=e+"="+o+r+"path=/; domain="+a,!t(e)!==o&&(a="."+i,document.cookie=e+"="+o+r+"path=/; domain="+a)}},deleteCookie:function(e){document.cookie=e+"=; path=/; Expires=Thu, 01 Jan 1970 00:00:01 GMT;"}}}]);
</script>
```

