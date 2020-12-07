

### 1 The number of Failed event   

The failed API call number coming through webhook is not always the same. 
For example, like this.

```
- one time 3 errors will come docomo network error, au network error and softbank network error. 
- there is another case, only one error will come.
```

Media4u has some logic in their side about sending error to webhook. 
As them one of the their side logic is this.


### 2 There are some cases failed event come before success event.  

On success case, there are 2 cases only `sent` status is sent to webhook or `failed` status is sent first then `sent` status is sent to webhook.   
But in any case `sent` status is sent after `failed` request. 
```
- some failed request is sent to webhook before success staus is sent.
- only success status is sent to webhook. 
```

**Ref**.  
Media4u side internal logic is like this. 
```
In the case API is requested to rakuten phone number (080-1111-2222 )
1. phone number 080-1111-2222 
2. media4u try to call each carrier's API from docomo, au, rakuten, softbank(sim)
3. docomo, au will return error and it is sent to digima webhook. 
4. SMS sending to rakuten succeed and SMS is sent to user. 
5. Media4u register `080-1111-2222` and carrier as `rakuten` in media4u's database
6. sent result is sent to digima webhook. 


In the case API is requested to rakuten phone number (080-1111-2222) next time.
7. media4u get carrier from their DB and sent SMS API request to Rakuten.
Their system knows the phone number's carrier since it's registered in DB and don't send API to docomo and au in this case. 
```

### Related Youtrack card. 
https://comvex.myjetbrains.com/youtrack/issue/DGM2-4322
