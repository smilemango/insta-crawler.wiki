# 로그인 방법

## Reqeust

아래의 주소로 POST방식으로 콜한다.

    https://www.instagram.com/accounts/login/ajax/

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

## Response

파라메터는 다음의 값을 보내준다.

    username: "xxxx@xxxx.xxx"
    password: "raw password"

