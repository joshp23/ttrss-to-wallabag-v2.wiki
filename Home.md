# Notes

## WORKING WITH THE Wallabag v2 API SETS

### Requesting a Token
*  A good initial password based call for token (closest to old Wallabag plugin behavior)
  
> POST '.$wallabag_url.' + 'oauth/v2/token' \  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;grant_type=password \  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;client_id='.$wallabag_client_id.' \   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;client_secret='.$wallabag_client_secret.' \  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;username='.$wallabag_username.' \  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;password='.$wallabag_password.'  

*  or try it the curl way

> curl -s "'.$wallabag_url.' + '/oauth/v2/token?grant_type=password&client_id=' + '.$client_id.' +'&client_secret=' + '.$client_secret.' + '&username=' + '.$wallabg_username.' + 'wallabag&password=' + '.$wallabag_password.'"  

*  Both methods should RETURN (a variation of)  

> HTTP/1.1 200 OK  
> // I skipped some lines here //  
> {  
> &nbsp;&nbsp;&nbsp;"access_token": "A_RANDOM_STRIG_ACCESS",  
> &nbsp;&nbsp;&nbsp;"expires_in": 3600,  
> &nbsp;&nbsp;&nbsp;"refresh_token": "A_RANDOM_STRING_REFRESH",  
> &nbsp;&nbsp;&nbsp;"scope": null,  
> &nbsp;&nbsp;&nbsp;"token_type": "bearer"  
> }

### Refreshing a Token
the refresh call server response set is the same as the initial auth call response set
 *  example server response on expired token 
 
> {  
> &nbsp;&nbsp;&nbsp;"error": "invalid_grant",  
> &nbsp;&nbsp;&nbsp;"error_description": "The access token provided has expired."  
> }

*  the call to refresh  

> POST '.$wallabag_url.' + '/oauth/v2/token' \  
> &nbsp;&nbsp;&nbsp;grant_type=refresh_token \  
> &nbsp;&nbsp;&nbsp;client_id='.$client_id.' \  
> &nbsp;&nbsp;&nbsp;client_secret='.$client_secret.' \  
> &nbsp;&nbsp;&nbsp;refresh_token='.$refresh_token.'  

### Posting an article
*  with a POST

> POST '.$wallabag_url.' + '/api/entries.json' \  
> &nbsp;&nbsp;&nbsp;&nbsp;"Authorization:Bearer '.$access_token.'" \  
> &nbsp;&nbsp;&nbsp;&nbsp;url="'.$article_url.'"   

*  with curl

> curl "'.$wallabag_url.' + '/api/entries.json' + '?access_token=' + '.$access_token.' + '&url=' + '.$article_url'"

*  success response

> HTTP/1.1 200 OK

### Other Error Responses

*   HTTP/1.1 400 Bad Request 
 
> {  
>    "error": "invalid_grant",   
>    "error_description": "Invalid username and password combination"  
> }  

or  

> {  
>    "error": "invalid_client",   
>    "error_description": "The client credentials are invalid"  
> }