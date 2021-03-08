# 스펙

## CAREER

<details markdown="1">
<summary>접기</summary>

* 스펙 추가

    <span style="color:red">POST</span> 
    spec/career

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

    <span style="color:red">PUT</span>
    spec/career

**request**

    {
        "language_id": 1,
        "user_id": "test@ajou.ac.kr",
        "language_grade": "씐나는 알바경험(수정2)",
        "language_date": "2021-03-01 ~ 2023-03-01",
        "language_name": "야호야호"
    }

**response**

    {
    "language_id": 1,
    "success": true
    }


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

</details>

## CERTIFICATE

<details markdown="1">
<summary>접기</summary>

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

</details>

## LANGUAGE

<details markdown="1">
<summary>접기</summary>

* 스펙 추가

    <span style="color:red">POST</span> spec/language

**request**

    {
        "user_id": "test@ajou.ac.kr",
        "language_name": "TOEIC",
        "language_grade": "320",
        "language_date" : "2023-03-01"
    }

**response**

    {
        "language_id": 1,
        "success": true
    }

* 스펙 수정

    <span style="color:red">PUT</span> spec/language

**request**

    not yet

**response**

    not yet

* 스펙 보기

    <span style="color:red">GET</span> spec/language

**parameters**

    user_id  // ex) test@ajou.ac.kr

**response**

    [
        {
            "language_id": 1,
            "user_id": "test@ajou.ac.kr",
            "language_name": "TOEIC",
            "language_grade": "320",
            "language_date" : "2023-03-01"
        },
    ]

* 스펙 삭제

    <span style="color:red">DELETE</span> spec/language

**parameters**

    user_id  // ex) test@ajou.ac.kr
    language_id  // ex) 3

**response**

    { success: true }

</details>

## ETC

<details markdown="1">
<summary>접기</summary>

* 스펙 추가

    <span style="color:red">POST</span> spec/etc

**request**

    {
        "user_id": "test@ajou.ac.kr",
        "etc_title": "골드승급전",
        "etc_content": "골드 승급",
        "etc_date" : "2023-03-01"
    }

**response**

    {
        "etc_id": 1,
        "success": true
    }

* 스펙 수정

    <span style="color:red">PUT</span> spec/etc

**request**

    not yet

**response**

    not yet

* 스펙 보기

    <span style="color:red">GET</span> spec/etc

**parameters**

    user_id  // ex) test@ajou.ac.kr

**response**

    [
        {
            "etc_id": 1,
            "user_id": "test@ajou.ac.kr",
            "etc_title": "골드승급전",
            "etc_content": "골드 승급",
            "etc_date" : "2023-03-01"
        },
    ]

* 스펙 삭제

    <span style="color:red">DELETE</span> spec/etc

**parameters**

    user_id  // ex) test@ajou.ac.kr
    etc_id  // ex) 3

**response**

    { success: true }


</details>