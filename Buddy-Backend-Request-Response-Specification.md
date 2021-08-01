# Buddy Backend Request Response Specification

---

## Contents
1. Member
2. Activity
3. Fee
4. Notification

---

1. Member

    1. SignUp

        | method | route |
        | :---: | :---: |
        | POST | /api/v1/member/signup |
    
        - Request Format
            - id: (string) 학번
            - department: (string) 소속 학부
            - name: (string) 이름
            - grade: (string) 학년
            - attendance: (string) 재학 여부
        
        - Request Body 예시
            ```json
            {
                "id": "20210000",
                "department": "CS",
                "name": "Joshua",
                "grade": "3",
                "attendance": "1",
            }
            ```
        
        - Response Format
            - error: (string) 에러 메시지 (정상 처리 시 "")
        
        - Response Body 예시
            ```json
            {
                "error": "mongo: no such documents"
            }
            ```

2. Activity


3. Fee


4. Notification