```html
<div id="referralWall" style="display:none;" data-public-token="replace-with-your-public-token">
    <div id="gfpHeader" style="text-align:center;padding:32px;border-bottom:1px solid #ccc">
      <img alt="Logo"
           style="max-width:100%"
           src="https://via.placeholder.com/100x100"/>
    </div>
    <div id="gfpMainContent" style="padding-top:32px;">
        <form id="gfpRefForm" style="padding-left:16px; padding-right:16px; display: flex;justify-content:center; align-items: center">
            <div style="width: 100%; max-width: 400px;text-align:center">
                <label for="gfpRefInput" style="font-size:2rem">Enter Referral Code</label>
                <p><input id="gfpRefInput" style="width:100%" type="text"/></p>
                <p id="gfpError" style="display:none;color:#c0392b">Invalid Referral Code</p>
                <p>
                    <button id="gfpInputButton"
                        class="button button-primary btn btn-primary action-button action_button">
                        <span id="gfpDefault">ENTER</span>
                        <span id="gfpLoading" style="display: none">Please wait...</span>
                    </button>
              </p>
              <p>To enter the website, please enter the Referral Code you were given.</p>
            </div>
        </form>
    </div>
</div>
<style type="text/css">
  #mobileNavBar{
  	z-index:99999 !important;
  }
</style>
<!-- do not change anything below this line -->

<script type="text/javascript">
   function blockerScoped(callback) {
     
    var goaffpro_identifiers = ["ref", "aff", "wpam_id", "sub_id", "click_id"];
    function getRefCode() {
        var ref = searchInQuery(goaffpro_identifiers, document.location.search);
        if (ref) return ref;
        ref = searchInQuery(goaffpro_identifiers, document.location.hash);
        if (ref) return ref;
        if (goaffpro_identifiers.indexOf('hash') > -1) {
            return document.location.hash && document.location.hash.substr(1);
        }
        return null;
    }

    function searchInQuery(identifiers, q) {
        if (!identifiers || identifiers.length === 0) return
        var query = q ? q : document.location.search;
        if (query.length > 0) {
            var parts = query.substring(1).split("&").map(function (item) {
                return item.split("=")
            });
            var refparts = parts.find(function (part) {
                return identifiers.indexOf(part[0].toLowerCase()) > -1
            });
            if (refparts) {
                return refparts[1];
            }
        }
    }

    function getCookie(cname) {
        var name = cname + "=";
        var decodedCookie = decodeURIComponent(document.cookie);
        var ca = decodedCookie.split(';');
        for (var i = 0; i < ca.length; i++) {
            var c = ca[i];
            while (c.charAt(0) == ' ') {
                c = c.substring(1);
            }
            if (c.indexOf(name) == 0) {
                return c.substring(name.length, c.length);
            }
        }
        return "";
    }

    var refcode = getRefCode() || getCookie('ref');
    //var discount = getCookie('discount_code');
     if (refcode !== "noref" && refcode){
         	gfpTestRef(refcode).then(callback)
    	} else {
        callback(false)
    }
}
  
  function gfpTestRef(refcode){
    const publicToken = document.getElementById('referralWall').dataset.publicToken;
    return fetch('https://api.goaffpro.com/partner/who_is_the_referrer?ref='+refcode,{
      headers:{
        'x-shop': publicToken
      }
    })
    .then((response)=>response.json())
    .then(({name})=>{
      if(name === undefined){
       	return false; 
      }else{
      		const elem = document.getElementById("how-did-you-hear-about-us-groupName")
    	  if(elem) {elem.value= name;}
	      return true;
      }
    }).catch((e)=>{
      console.log(e)
      return false;
    })
  }
blockerScoped(function(hasRef){
    if(!hasRef){
        //show the referral wall
        const div = document.getElementById('referralWall');
        div.style.zIndex = "999999999"
        div.style.position = 'fixed';
		div.style.top = "0px";
        div.style.left = "0px";
        div.style.right = "0px";
        div.style.bottom = "0px";
        div.style.backgroundColor = "#fff";
        div.style.display = "block";
        var orig = document.body.style.overflow;
        document.body.style.overflow = "hidden";
        document.getElementById('gfpRefForm').onsubmit = function(e){
            if(e) {
                e.preventDefault();
                e.stopPropagation();
            }
          document.getElementById('gfpError').style.display = "none"
          document.getElementById('gfpInputButton').disabled = "1"
          document.getElementById('gfpDefault').style.display = "none";
          document.getElementById('gfpLoading').style.display = "inline"
          const input = document.getElementById('gfpRefInput').value;
          gfpTestRef(input).then((res)=>{
            if(res){
                  const u = new URL(window.location);
                  u.searchParams.set("ref",input)
                  window.location = u.href
            }else{
                document.getElementById('gfpInputButton').removeAttribute('disabled')
                document.getElementById('gfpDefault').style.display = "inline";
                document.getElementById('gfpLoading').style.display = "none"
                document.getElementById('gfpError').style.display = "block"

     
            }
          })
        }
    }
});
  </script>
```