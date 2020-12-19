Request:

***

Method: POST
URL:http://localhost:5400/student/updateStudent
BODY(JSON):
{
    "student":{
        "name":"dev",
        "city":"kolkata"
    },
    "id":2
}

***

Response:
{
    "status": 200,
    "data": {
        "msg": "Updated Sucessfully"
    }
}