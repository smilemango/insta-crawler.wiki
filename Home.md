# 첫페이지로 이동

https://www.instagram.com/

## Request

    Host: www.instagram.com
    User-Agent: Mozilla/5.0 (Windows NT 6.1; rv:53.0) Gecko/20100101 Firefox/53.0
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate, br
    Connection: keep-alive
    Upgrade-Insecure-Requests: 1

## Response

    Content-Type: text/html
    X-Frame-Options: SAMEORIGIN
    Cache-Control: private, no-cache, no-store, must-revalidate
    Pragma: no-cache
    Expires: Sat, 01 Jan 2000 00:00:00 GMT
    Vary: Cookie, Accept-Language, Accept-Encoding
    Content-Language: en
    Date: Thu, 18 May 2017 07:04:59 GMT
    Strict-Transport-Security: max-age=86400
    Set-Cookie: sessionid=; expires=Thu, 01-Jan-1970 00:00:00 GMT; Max-Age=0; Path=/; HttpOnly; Domain=instagram.comrur=FRC; Path=/csrftoken=PLAM8sy0b4uACXD0ucOxPflbnKLZOHwS; expires=Thu, 17-May-2018 07:04:59 GMT; Max-Age=31449600; Path=/; Securemid=WR1HmwAEAAFPuR_HTlcUdqabVwts; expires=Wed, 13-May-2037 07:04:59 GMT; Max-Age=630720000; Path=/
    Content-Length: 9162
    X-Cache: MISS from 192.168.3.181
    Connection: keep-alive

## Body

첫페이지의 소스

# 로그인 요청

## Request

아래의 주소로 POST방식으로 콜한다.

    https://www.instagram.com/accounts/login/ajax/

### Header

헤더는 다음의 내용으로 전달한다.

    Host: www.instagram.com
    User-Agent: Mozilla/5.0 (Windows NT 6.1; rv:53.0) Gecko/20100101 Firefox/53.0
    Accept: */*
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate, br
    X-CSRFToken: 6VEnDTMwKiX3g0vGVvBucJLJ9vaOmfku
    X-Instagram-AJAX: 1
    Content-Type: application/x-www-form-urlencoded
    X-Requested-With: XMLHttpRequest
    Referer: https://www.instagram.com/
    Content-Length: 51
    Cookie: mid=WRq09gAEAAF1Ypa2afCJ7qC1hDoy; s_network=""; rur=FRC; ig_vw=1920; ig_pr=1; csrftoken=6VEnDTMwKiX3g0vGVvBucJLJ9vaOmfku
    Connection: keep-alive

### Body

파라메터는 다음의 값을 보내준다.

    username: "xxxx@xxxx.xxx"
    password: "raw password"

## Response

### Header

    Content-Type: application/json
    Vary: Cookie, Accept-Language
    Cache-Control: private, no-cache, no-store, must-revalidate
    Pragma: no-cache
    Expires: Sat, 01 Jan 2000 00:00:00 GMT
    Content-Language: en
    Date: Thu, 18 May 2017 04:19:34 GMT
    Strict-Transport-Security: max-age=86400
    Set-Cookie: target=""; expires=Thu, 01-Jan-1970 00:00:00 GMT; Max-Age=0; Path=/
    csrftoken=lX8b8LTdVpwKbmVFX8TIvI8cT2zSfSq0; expires=Thu, 17-May-2018 04:19:34 GMT; Max-Age=31449600; Path=/; Secure
    rur=FRC; Path=/
    ds_user_id=5470068000; expires=Wed, 16-Aug-2017 04:19:34 GMT; Max-Age=7776000; Path=/
    sessionid=IGSCe1cd587d6938ded02ef2be813a7d570c1fb3733bafe1ba060094bf291e5544bd%3AsxBBkK5lg2T3OU22xTXdjYWd8iIAevyH%3A%7B%22_auth_user_id%22%3A5470068000%2C%22_auth_user_backend%22%3A%22accounts.backends.CaseInsensitiveModelBackend%22%2C%22_auth_user_hash%22%3A%22%22%2C%22_token_ver%22%3A2%2C%22_token%22%3A%225470068000%3AEZhc8LvjOLgNcTtA4umDaVF38wpEqeEP%3A7834c102e10f7e4a09d4fb796908acd9b14fd653c6cd9a27643e78dcc08ffcb6%22%2C%22_platform%22%3A4%2C%22last_refreshed%22%3A1495081174.8066046238%7D; expires=Wed, 16-Aug-2017 04:19:34 GMT; HttpOnly; Max-Age=7776000; Path=/; Secure
    Content-Length: 53
    X-Cache: MISS from 192.168.3.181
    Connection: keep-alive


### Body

JSON으로 응답이 온다.

    authenticated:true
    user:true
    status:"ok"

# API 호출시

## Request

https://www.instagram.com/graphql/query/?query_id=17851374694183129&id=1792369123&first=10

### Header

    Host: www.instagram.com
    User-Agent: Mozilla/5.0 (Windows NT 6.1; rv:53.0) Gecko/20100101 Firefox/53.0
    Accept: */*
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate, br
    X-Requested-With: XMLHttpRequest
    Referer: https://www.instagram.com/kegyu223/followers/
    Cookie: rur=ATN; csrftoken=Ip9OnReynfeYKaVXu62BjXpG9Vd2F5zX; mid=WR1HmwAEAAFPuR_HTlcUdqabVwts; ig_vw=1920; ig_pr=1; ds_user_id=5470068000; sessionid=IGSC00231520e87a274e7f6e626b875f1d32aa18387ca3291091b0db509f0a192d0e%3AP7G4ZlW61JV461xbEmbxsyOvq0pkLqOT%3A%7B%22_auth_user_id%22%3A5470068000%2C%22_auth_user_backend%22%3A%22accounts.backends.CaseInsensitiveModelBackend%22%2C%22_auth_user_hash%22%3A%22%22%2C%22_token_ver%22%3A2%2C%22_token%22%3A%225470068000%3ApvXiM3VuhbVT5ThSf8d0h1iv1i8PoTxt%3A75246f75d8e211343cbb2c71e609e2fb7f3c05872918f9cf4900edcd0ba3e8fe%22%2C%22_platform%22%3A4%2C%22last_refreshed%22%3A1495091675.6338095665%2C%22asns%22%3A%7B%22time%22%3A1495091676%2C%22106.241.135.10%22%3A3786%7D%7D; s_network=""
    Connection: keep-alive

## Response

### Header

    Content-Type: application/json
    Vary: Cookie, Accept-Language, Accept-Encoding
    Cache-Control: private, no-cache, no-store, must-revalidate
    Pragma: no-cache
    Expires: Sat, 01 Jan 2000 00:00:00 GMT
    Content-Language: en
    Date: Thu, 18 May 2017 07:19:41 GMT
    Strict-Transport-Security: max-age=86400
    Set-Cookie: csrftoken=Ip9OnReynfeYKaVXu62BjXpG9Vd2F5zX; expires=Thu, 17-May-2018 07:19:41 GMT; Max-Age=31449600; Path=/; Secure
rur=ATN; Path=/
ds_user_id=5470068000; expires=Wed, 16-Aug-2017 07:19:41 GMT; Max-Age=7776000; Path=/
    Content-Length: 3557
    X-Cache: MISS from 192.168.3.181
    Connection: keep-alive

## Body

JSON Object

# 참고자료
* CSRF : http://jays1204.github.io/web/node.js/2015/12/14/csrf.html