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

        - Response Body 예시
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
            - grade: (number) 학년 (1-4)
            - attendance: (number) 재학 여부 (0: 재학, 1: 휴학: 2: 졸업)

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

        - Response Body 예시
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
            - error: (string) 에러 메시지 (로그인 성공 시 "")

        - Response Body 예시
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



    5. Exit - 회원 탈퇴 신청



    6. Exits - 회원 탈퇴 신청 목록



    7. Delete - 회원 가입 승인 거부 및 회원 탈퇴 처리



    8. CancelExit - 회원 탈퇴 신청 취소



    9. Search - 회원 검색



    10. Update - 회원 정보 갱신



    11. ApplyGraduate - 졸업 신청



    12. GraduateApplies - 졸업 신청자 조회



    13. CancelGraduate - 졸업 신청 취소



    14. ApproveGraduate - 졸업 처리



    15. Graduates - 졸업자 목록 조회



<br>

2. Activity

<br>

3. Fee

<br>

4. Notification