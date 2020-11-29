Adds a simply select field with a list of affiliates for your customers to choose from and credit the sale to. You can add this anywhere in your store theme file. Make sure you replace the `token` with the x-goaffpro-public-token. You can get this token from Settings -> Advanced Settings -> API Keys section of the app.

You can style the `goaffpro-picker` select field any way you like
```html

<select id="goaffpro-picker"></select>

<script type="text/javascript">

window.GoaffproAffiliatePicker = {
 token:'replace-this-with-public-token'
}

!function(e){var o={};function t(n){if(o[n])return o[n].exports;var r=o[n]={i:n,l:!1,exports:{}};return e[n].call(r.exports,r,r.exports,t),r.l=!0,r.exports}t.m=e,t.c=o,t.d=function(e,o,n){t.o(e,o)||Object.defineProperty(e,o,{enumerable:!0,get:n})},t.r=function(e){"undefined"!=typeof Symbol&&Symbol.toStringTag&&Object.defineProperty(e,Symbol.toStringTag,{value:"Module"}),Object.defineProperty(e,"__esModule",{value:!0})},t.t=function(e,o){if(1&o&&(e=t(e)),8&o)return e;if(4&o&&"object"==typeof e&&e&&e.__esModule)return e;var n=Object.create(null);if(t.r(n),Object.defineProperty(n,"default",{enumerable:!0,value:e}),2&o&&"string"!=typeof e)for(var r in e)t.d(n,r,function(o){return e[o]}.bind(null,r));return n},t.n=function(e){var o=e&&e.__esModule?function(){return e.default}:function(){return e};return t.d(o,"a",o),o},t.o=function(e,o){return Object.prototype.hasOwnProperty.call(e,o)},t.p="",t(t.s=0)}([function(e,o,t){e.exports=t(1)},function(e,o,t){const n=t(2);"undefined"!=typeof GoaffproAffiliatePicker&&GoaffproAffiliatePicker.token&&async function(){const{affiliates:e}=await fetch("https://api.goaffpro.com/v1/sdk/affiliates",{headers:{"x-goaffpro-public-token":GoaffproAffiliatePicker.token}}).then(e=>e.json()),o=document.querySelector("#goaffpro-picker");o.onchange=function(e){var o=e.target.value;"undefined"!=typeof setCookie?setCookie("ref",o):n.setCookie("ref",o)};const t=document.createElement("option");t.value="",t.innerText="",o.appendChild(t);for(const t of e){const e=document.createElement("option");e.value=t.ref_code,e.innerText=t.name,o.appendChild(e)}o.value=getCookie("ref")}()},function(e,o){function t(e){for(var o=e+"=",t=decodeURIComponent(document.cookie).split(";"),n=0;n<t.length;n++){for(var r=t[n];" "==r.charAt(0);)r=r.substring(1);if(0==r.indexOf(o))return r.substring(o.length,r.length)}return""}e.exports={getCookie:t,setCookie:function(e,o){var n=window.__goaffpro&&window.__goaffpro.cookie_duration>-1?window.__goaffpro.cookie_duration:604800,r="";n&&(r="; expires="+new Date((new Date).getTime()+1e3*n).toUTCString()+";");var i=location.host,f=i.split(".");if(1===f.length)document.cookie=e+"="+o+r+"; path=/";else{f.shift();var a="."+f.join(".");document.cookie=e+"="+o+r+"path=/; domain="+a,!t(e)!==o&&(a="."+i,document.cookie=e+"="+o+r+"path=/; domain="+a)}},deleteCookie:function(e){document.cookie=e+"=; path=/; Expires=Thu, 01 Jan 1970 00:00:01 GMT;"}}}]);
</script>
```

