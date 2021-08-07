# Buddy Backend API Specification

## Contents

1. Member
2. Activity
3. Fee
4. Notification

<br>

0. Server Domain:Port

    localhost:3000 (추후 변경 예정)

<br>

1. Member

    1. SignIn - 회원 로그인

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/signin | member |

        - Request
            - id: (string) 학번
            - password: (string) 비밀번호

        - Request Body example
            ```json
            {
                "id": "20210000",
                "password": "asdf1234"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (로그인 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "password mismatch"
            }
            ```

    2. SignUp - 회원 가입 신청

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/signup | - |

        - Request
            - id: (string) 학번
            - name: (string) 이름
            - department: (string) 소속 학부
            - phone: (string) 전화번호
            - email: (string) 메일 주소
            - grade: (number) 학년 (1 이상의 정수)
            - attendance: (number) 재학 여부 (재학: 0, 휴학: 1: 졸업: 2)

        - Request Body example
            ```json
            {
                "id": "20210000",
                "name": "홍길동",
                "department": "시각디자인학과",
                "phone": "010-1234-5678",
                "email": "gildong@gmail.com",
                "grade": 1,
                "attendance": 0
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회원 가입 신청 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "under review"
            }
            ```

    3. SignUps - 회원 가입 신청 목록 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/member/signups | manager |

        - Response
            - signups: (Array&lt;JSON&gt;) 회원 가입 신청자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "signups": [
                    {
                        "id": "20190000",
                        "name": "김희동",
                        "department": "스포츠레저학과",
                        "phone": "010-1234-5678",
                        "email": "heedong@gmail.com",
                        "grade": 3,
                        "attendance": 0
                    },
                    {
                        "id": "20200299",
                        "name": "이기철",
                        "department": "물리학과",
                        "phone": "010-9876-5432",
                        "email": "lee@naver.com",
                        "grade": 2,
                        "attendance": 1
                    }
                ],
                "error": ""
            }
            ```

    4. Approve - 회원 가입 승인

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/approve | manager |

        - Request
            - ids: (Array&lt;string&gt;) 회원 가입을 승인할 신청자들의 학번 List

        - Request Body example
            ```json
            {
                "ids": [
                    "20210000",
                    "20180020",
                    "20170011"
                ]
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회원 가입 승인 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    5. Exit - 회원 탈퇴 신청

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/exit | member |

        - Request
            - id: (string) 탈퇴 신청하는 회원의 학번

        - Request Body example
            ```json
            {
                "id": "20210000"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (탈퇴 신청 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "already on delete"
            }
            ```

    6. Exits - 회원 탈퇴 신청 목록

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/member/exits | manager |

        - Response
            - exits: (Array&lt;JSON&gt;) 회원 탈퇴 신청자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "exits": [
                    {
                        "id": "20190000",
                        "name": "김희동",
                        "department": "스포츠레저학과",
                        "phone": "010-1234-5678",
                        "email": "heedong@gmail.com",
                        "grade": 3,
                        "attendance": 0
                    },
                    {
                        "id": "20200299",
                        "name": "이기철",
                        "department": "물리학과",
                        "phone": "010-9876-5432",
                        "email": "lee@naver.com",
                        "grade": 2,
                        "attendance": 1
                    }
                ],
                "error": ""
            }
            ```

    7. Delete - 회원 가입 승인 거부 및 회원 탈퇴 처리

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/delete | manager |

        - Request
            - ids: (Array&lt;string&gt;) 회원 가입 승인 거부/탈퇴 처리하는 신청자/회원들의 학번 List

        - Request Body example
            ```json
            {
                "ids": [
                    "20210000",
                    "20180020",
                    "20170011"
                ]
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회원 가입 승인 거부/탈퇴 처리 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    8. CancelExit - 회원 탈퇴 신청 취소

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/cancelexit | member |

        - Request
            - id: (string) 탈퇴 신청을 취소하는 회원의 학번

        - Request Body example
            ```json
            {
                "id": "20210000"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (탈퇴 신청 취소 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "not on delete"
            }
            ```

    9. Search - 회원 검색

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/search | member |

        - Request
            - filter: (JSON) 검색하고자 하는 회원 정보 (학번, 이름, 소속 학부, 학년 중 0개 이상 택)

        - Request Body example
            ```json
            {
                "filter": {
                    "id": "20210000",
                    "name": "홍길동",
                    "department": "소프트웨어학부",
                    "grade": 1
                }
            }
            ```

        - Response
            - members: (Array&lt;JSON&gt;) 회원 검색 결과
            - error: (string) 에러 메시지 (회원 검색 성공 시 "")

        - Response Body example
            ```json
            {
                "members": [
                    {
                        "id": "20210000",
                        "name": "홍길동",
                        "department": "소프트웨어학부",
                        "email": "gildong@gmail.com",
                        "grade": 1
                    }
                ],
                "error": ""
            }
            ```

    10. Update - 회원 정보 갱신

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/update | member |

        - Request
            - update: (JSON) 갱신하고자 하는 회원 정보 (비밀번호, 이름, 소속 학부, 전화번호, 이메일, 학년, 재학 여부 중 0개 이상 택)

        - Request Body example
            ```json
            {
                "update": {
                    "password": "asdf1234",
                    "name": "홍길동",
                    "department": "소프트웨어학부",
                    "phone": "010-1234-5678",
                    "email": "gildong@yahoo.com",
                    "grade": 1,
                    "attendance": 1
                }
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회원 정보 갱신 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    11. ApplyGraduate - 졸업 신청

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/applygraduate | member |

        - Request
            - id: (string) 졸업 신청는 회원의 학번

        - Request Body example
            ```json
            {
                "id": "20210000"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (졸업 신청 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "already on graduate"
            }
            ```

    12. GraduateApplies - 졸업 신청자 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/member/graduateapplies | manager |

        - Response
            - applies: (Array&lt;JSON&gt;) 졸업 신청자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "applies": [
                    {
                        "id": "20190000",
                        "name": "김희동",
                        "department": "스포츠레저학과",
                        "phone": "010-1234-5678",
                        "email": "heedong@gmail.com",
                        "grade": 4,
                        "attendance": 0
                    },
                    {
                        "id": "20200299",
                        "name": "이기철",
                        "department": "물리학과",
                        "phone": "010-9876-5432",
                        "email": "lee@naver.com",
                        "grade": 4,
                        "attendance": 0
                    }
                ],
                "error": ""
            }
            ```

    13. CancelGraduate - 졸업 신청 취소

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/cancelgraduate | member |

        - Request
            - id: (string) 졸업 신청을 취소하는 회원의 학번

        - Request Body example
            ```json
            {
                "id": "20210000"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (졸업 신청 취소 성공 시 "")

        - Response Body example
            ```json
            {
                "error": "not on graduate"
            }
            ```

    14. ApproveGraduate - 졸업 처리

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/member/approvegraduate | manager |

        - Request
            - ids: (Array&lt;string&gt;) 졸업 처리하는 회원들의 학번 List

        - Request Body example
            ```json
            {
                "ids": [
                    "20210000",
                    "20180020",
                    "20170011"
                ]
            }
            ```

        - Response
            - error: (string) 에러 메시지 (졸업 처리 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    15. Graduates - 졸업자 목록 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/member/graduateapplies | manager |

        - Response
            - graduates: (Array&lt;JSON&gt;) 졸업자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "graduates": [
                    {
                        "id": "20190000",
                        "name": "김희동",
                        "department": "스포츠레저학과",
                        "phone": "010-1234-5678",
                        "email": "heedong@gmail.com",
                        "grade": 4,
                        "attendance": 2
                    },
                    {
                        "id": "20200299",
                        "name": "이기철",
                        "department": "물리학과",
                        "phone": "010-9876-5432",
                        "email": "lee@naver.com",
                        "grade": 4,
                        "attendance": 2
                    }
                ],
                "error": ""
            }
            ```

<br>

2. Activity

    1. Search - 활동 검색

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/search | member |

        - Request
            - filter: (JSON) 검색하고자 하는 활동 정보 (시작일, 종료일, 장소, 종류, 설명, 참여자 중 0개 이상 택)

        - Request Body example
            ```json
            {
                "filter": {
                    "start": "1628249722",
                    "end": "1628249722",
                    "place": "cafe",
                    "type": "study",
                    "description": "Study",
                    "participants": "홍길동"
                }
            }
            ```

        - Response
            - activities: (Array&lt;string&gt;) 활동 검색 결과
            - error: (string) 에러 메시지 (활동 검색 성공 시 "")

        - Response Body example
            ```json
            {
                "activities": [
                    {
                        "start": "1628249722",
                        "end": "1628249722",
                        "place": "cafe",
                        "type": "study",
                        "description": "Study start!",
                        "participants": "홍길동, 김철수"
                    }
                ],
                "error": ""
            }
            ```
            
    2. Update - 활동 정보 갱신

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/update | manager |

        - Request
            - update: (JSON) 갱신하고자 하는 활동 정보 (시작일, 종료일, 장소, 종류, 설명, 참여자 중 0개 이상 택)

        - Request Body example
            ```json
            {
                "update": {
                    "_id": "610d458b79e122ea1d150cd6",
                    "start": "1628249722",
                    "end": "1628249722",
                    "place": "cafe",
                    "type": "study",
                    "description": "Study End!",
                    "participants": "홍길동"
                }
            }
            ```

        - Response
            - error: (string) 에러 메시지 (활동 정보 갱신 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```
            
    3. Delete - 활동 삭제 처리

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/delete | manager |

        - Request
            - _id: (string) 삭제할 활동 id

        - Request Body example
            ```json
            {
                "_id": "610d458b79e122ea1d150cd6"
            }
            ```

        - Response
            - error: (string) 에러 메시지 (활동 삭제 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```
            
    4. Participants - 활동 참여자 목록 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/participants | manager |

        - Request
            - _id: (string) 참여자 목록을 볼 활동 id 

        - Request Body example
            ```json
            {
                "_id": "610d458b79e122ea1d150cd6"
            }
            ```

        - Response
            - members: (Array&lt;string&gt;) 활동 참여자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "members": [
                    {
                        "id": "20180000",
                        "name": "홍길동",
                        "department": "스포츠레저학과",
                        "phone": "010-1234-5678",
                        "email": "gildong@gmail.com",
                        "grade": 4,
                        "attendance": 0
                    },
                    {
                        "id": "20190000",
                        "name": "김철수",
                        "department": "국어국문학과",
                        "phone": "010-5678-1234",
                        "email": "chulsoo@gmail.com",
                        "grade": 3,
                        "attendance": 0
                    }
                ],
                "error": ""
            }
            ```

    5. ApplyP - 활동 지원

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | PUT | /api/v1/activity/applyp | member |

        - Request
            - _id : (string) 활동 고유 ID
            - member_id : (string) 활동 신청 회원 ID

        - Request Body example
            ```json
            {
                "_id": "610d4cfa567af2cc318e7f97",
                "member_id": "20172227"
            }

        - Response
            - error: (string) 에러 메시지 (활동 신청 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    6. Papplies - 활동 지원자 목록 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/activity/papplies | manager |

        - Request
            - _id : (string) 활동 고유 ID

        - Request Body example
            ```json
            {
                "_id": "610d4cfa567af2cc318e7f97"
            }

        - Response
            - papplies: (Array&lt;JSON&gt;)활동 지원자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "data": {
                    "papplies": [
                        {
                            "id": "20172229",
                            "name": "홍길동",
                            "department": "나노전자물리학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail1",
                            "attendance": 0
                        },
                        {
                            "id": "20171718",
                            "name": "홍길동2",
                            "department": "정보보안암호수학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail2",
                            "attendance": 0
                        }
                    ]
                },
                "error": ""
            }
            ```

    7. ApproveP - 활동 참여 승인

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | PUT | /api/v1/activity/approvep | manager |
        
        - Request
            - _id: (string )활동 고유 ID
            - member_ids: (Array&lt;string&gt;)참여 승인 회원 ID
            
        - Request Body example
            ```json
            {
                "_id": "610d4cfa567af2cc318e7f97",
                "member_ids": [
                    "20172227",
                    "20171718"
                ]
            }

        - Response
            - error: (string) 에러 메시지 (참여 승인 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    8. RejectP - 활동 참여 거절

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | PUT | /api/v1/activity/rejectp | manager |
        
        - Request
            - _id : (string) 활동 고유 ID
            - member_ids : (Array&lt;string&gt;) 참여 신청을 거절할 회원들의 ID List
            
        - Request Body example
            ```json
            {
                "_id": "610d4cfa567af2cc318e7f97",
                "member_ids": [
                    "20172227",
                    "20171718"
                ]
            }

        - Response
            - error: (string) 에러 메시지 (활동 참여 거절 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    9. CancelP - 활동 참여 신청 취소

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | PUT | /api/v1/activity/cancelp | member |
        
        - Request
            - _id : (string) 활동 고유 ID
            - member_id : (string) 활동 참여를 취소 신청하는 회원의 ID

        - Request Body example
            ```json
            {
                "_id": "610d4cfa567af2cc318e7f97",
                "member_id": "20172227"
            }

        - Response
            - error: (string) 에러 메시지 (참여 신청 취소 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```

    10. ApplyC - 활동 참여 취소 신청

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/applyc | member |
    
        - Request
            - activity_id: (string) 활동 ID
            - member_id: (string) 신청자 ID
        
        - Request Body example
            ```json
            {
                "activity_id": "610bf6b09a38451598148a25",
                "member_id": "610bf6b09a38451598148a55",
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

    11. CancelC - 활동 참여 취소 신청 취소

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/cancelc | member |
    
        - Request
            - activity_id: (string) 활동 ID
            - member_id: (string) 신청자 ID
        
        - Request Body example
            ```json
            {
                "activity_id": "610bf6b09a38451598148a25",
                "member_id": "610bf6b09a38451598148a55",
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

    12. Capplies - 취소 신청자 리스트 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/capplies | manager |
    
        - Request
            - activity_id: (string) 활동 ID
        
        - Request Body example
            ```json
            {
                "activity_id": "610bf6b09a38451598148a25",
            }
            ```
        
        - Response
            - participants: (Array&lt;string&gt;) 참가자 리스트
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                [
                    "20000808"
                    "19990803"
                ],
                "error": "mongo: no such documents"
            }
            ```    

    13. ApproveC - 참여 취소 신청 승인

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/approvec | manager |
    
        - Request
            - activity_id: (string) 활동 ID
            - member_id : (string) 멤버 ID
        
        - Request Body example
            ```json
            {
                "activity_id": "690bf6b09a38451598148a25",
                "member_id": "610bf6b09a38451598148a55"
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

    14. RejectC - 참여 취소 신청 거부

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/rejectc | manager |
    
        - Request
            - activity_id: (string) 활동 ID
            - member_id : (string) 멤버 ID
        
        - Request Body example
            ```json
            {
                "activity_id": "610bf6b09a38451598148a25",
                "member_id": "610bf6b09a38451598148a55"
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

<br>

3. Fee

    1. Create - 회비 내역 생성

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/fee/create | manager |

        - Request
            - year: (number) 연도
            - semester: (number) 학기
            - amount: (number) 금액

        - Request Body example
            ```json
            {
                "year": 2021,
                "semester": 2,
                "amount": 40000
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회비 내역 생성 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```
            
    2. Submit - 회비 납부 신청

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/fee/submit | member |

        - Request
            - member_id: (string) 학번
            - year: (number) 연도
            - semester: (number) 학기
            - amount: (number) 금액

        - Request Body example
            ```json
            {   
                "member_id": "20190000",
                "year": 2021,
                "semester": 2,
                "amount": 20000
            }
            ```

        - Response
            - error: (string) 에러 메시지 (회비 납부 신청 성공 시 "")

        - Response Body example
            ```json
            {
                "error": ""
            }
            ```
            
    3. Amount - 회비 납부 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/fee/create | manager |

        - Request
            - member_id: (string) 학번
            - year: (number) 연도
            - semester: (number) 학기

        - Request Body example
            ```json
            {
                "member_id": "20190000",
                "year": 2021,
                "semester": 2,
            }
            ```

        - Response
            - sum: (number) 총 납부한 회비 금액
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "sum": 20000,
                "error": ""
            }
            ```

    6. Dones - 회비 납부자 명단 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/fee/dones | manager|
        
        - Request
            - year: (number) 납부자를 조회할 연도
            - semester: (number) 납부자를 조회할 학기

        - Request Body example
            ```json
            {
                "year": 2021,
                "semester": 1
            }

        - Response
            - dones: (Array&lt;JSON&gt;) 회비 납부자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "data": {
                    "dones": [
                        {
                            "id": "20172229",
                            "name": "홍길동",
                            "department": "나노전자물리학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail1",
                            "attendance": 0
                        },
                        {
                            "id": "20171718",
                            "name": "심청이",
                            "department": "정보보안암호수학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail2",
                            "attendance": 0
                        }
                    ]
                },
                "error": ""
            }
            ```

    7. Yets - 회비 미납자 명단 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/fee/yets | manager |
        
        - Request
            - year:(number) 미납자를 조회할 연도
            - semester:(number) 미납자를 조회할 학기
            
        - Request Body example
            ```json
            {
                "year": 2021,
                "semester": 1
            }

        - Response
            - dones: (Array&lt;JSON&gt;) 미납자 목록
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "data": {
                    "yets": [
                        {
                            "id": "20172229",
                            "name": "홍길동",
                            "department": "나노전자물리학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail1",
                            "attendance": 0
                        },
                        {
                            "id": "20171718",
                            "name": "심청이",
                            "department": "정보보안암호수학과",
                            "grade": "1",
                            "phone": "010-2021-0001",
                            "email": "testmail2",
                            "attendance": 0
                        }
                    ]
                },
                "error": ""
            }
            ```
    10. All - 회비 내역 조회

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | GET | /api/v1/fee/all | member |
        
        - Request
            - year: (number) 회비 내역을 조회할 연도
            - semester: (number) 회비 내역을 조회할 학기
            
        - Request Body example
            ```json
            {
                "year": 2021,
                "semester": 1
            }

        - Response
            - logs: (Array&lt;JSON&gt;) 회비 내역
            - error: (string) 에러 메시지 (쿼리 성공 시 "")

        - Response Body example
            ```json
            {
                "data": {
                    "logs": [
                          {
                            "id": "610521781cc9c3cc51f7c06c",
                            "member_id": "20172229",
                            "amount": "15000",
                            "type": "approved",
                            "updated_at": "0"
                          },
                          {
                            "id": "610521791cc9c3cc51f7c06d",
                            "member_id": "20190002",
                            "amount": "10000",
                            "type": "approved",
                            "updated_at": "0"
                          }
                    ]
                },
                "error": ""
            }
            ```

    11. Approve - 회비 납부 요청 승인

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/applyc | manager |
    
        - Request
            - ids : (&lt;Array&gt;string) 납부 요청 목록
        
        - Request Body example
            ```json
            {
                "ids": [
                    610bf6b09a38451598148a25",
                    "610bf6b09a38451598148a55",
                ]
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```    

    12. Reject - 회비 납부 처리 (거부)

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/applyc | manager |
    
        - Request
            - ids : (&lt;Array&gt;string) 납부 요청 목록
        
        - Request Body example
            ```json
            {
                "ids": [
                    610bf6b09a38451598148a25",
                    "610bf6b09a38451598148a55",
                ]
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```    

    13. Deposit - 입금/지출 처리

        | method | route | priviledge |
        | :---: | :---: | :---: |
        | POST | /api/v1/activity/applyc | manager |
    
        - Request
            - year : (string) 연도
            - semester : (string) 학기
            - amount : (string) 금액

        - Request Body example
            ```json
            {
                "year" : "2021",
                "semester" : "4",
                "amount" : "10000"
            }
            ```
        
        - Response
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body example
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

<br>

4. Notification