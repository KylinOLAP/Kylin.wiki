Kypin securicty authorization is based on basic access authorization, so when you want to use API in your javascript,you need to involve the authorization info in http headers.


Here is a demo show how to use Kylin-QA Query API.
------------------------------------------------------------------------------------------------------------------
$.ajaxSetup({
      headers: { 'Authorization': "Basic eWFu**********Xb3JsZA==", 'Content-Type': 'application/json;charset=utf-8' } // use your own authorization code here
    });
    var request = $.ajax({
       url: "http://kylin-qa.corp.ebay.com/kylin/api/query",
       type: "POST",
       data: '{"sql":"select count(*) from PL_KWSLRITM_SUMMARY;","offset":0,"limit":50000,"acceptPartial":true,"project":"Nous"}',
       dataType: "json"
    });
    request.done(function( msg ) {
       alert(msg);
    }); 
    request.fail(function( jqXHR, textStatus ) {
       alert( "Request failed: " + textStatus );
  });

------------------------------------------------------------------------------------------------------------------ 


For what is basic access authorization ,click here http://en.wikipedia.org/wiki/Basic_access_authentication
keypoint:
 1.add basic access authorization info in heders.
 2.use right ajax type and right data synax