# 스펙

## CAREER
    
* 스펙 추가

    <span style="color:red">POST</span> spec/career

**request**

    {
        "user_id": "test@ajou.ac.kr",
        "career_office": "test second BBAAM",
        "career_content": "this is second test",
        "career_date" : "2021-03-01"
    }

**response**

    {
        "career_id": 7,
        "success": true
    }

* 스펙 수정

    <span style="color:red">PUT</span> spec/career

**request**

    아직

**response**

* 스펙 보기

    <span style="color:red">GET</span> spec/career

**parameters**

    user_id  // ex) test@ajou.ac.kr

**response**
    [
        {
            "career_id": 1,
            "user_id": "test@ajou.ac.kr",
            "career_office": "test second BBAAM",
            "career_content": "this is second test",
            "career_date": "2021-03-01"
        },
        {
            "career_id": 2,
            "user_id": "test@ajou.ac.kr",
            "career_office": "야호야호",
            "career_content": "씐나는 알바경험",
            "career_date": "2021-03-01 ~ 2023-03-01"
        }
    ]

* 스펙 삭제

    <span style="color:red">DELETE</span> spec/career

**parameters**

    user_id  // ex) test@ajou.ac.kr
    career_id  // ex) 3

**response**

    { success: true }


## CERTIFICATE

* 스펙 추가

    <span style="color:red">POST</span> spec/certificate

**request**

    {
        "user_id": "test@ajou.ac.kr",
        "certificate_name": "골드",
        "certificate_date": "2021-03-01",
        "certificate_endDate" : "2023-03-01"
    }

**response**

    {
        "certificate_id": 1,
        "success": true
    }

* 스펙 수정

    <span style="color:red">PUT</span> spec/certificate

**request**

    not yet

**response**

    not yet

* 스펙 보기

    <span style="color:red">GET</span> spec/certificate

**parameters**

    user_id  // ex) test@ajou.ac.kr

**response**
    [
        {
            "certificate_id": 1,
            "user_id": "test@ajou.ac.kr",
            "certificate_name": "골드",
            "certificate_date": "2021-03-01",
            "certificate_endDate": "2023-03-01"
        },
    ]

* 스펙 삭제

    <span style="color:red">DELETE</span> spec/certificate

**parameters**

    user_id  // ex) test@ajou.ac.kr
    certificate_id  // ex) 3

**response**

    { success: true }


## LANGUAGE

## ETC