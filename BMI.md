import math
weight = float(input("몸무게를 입력하세요"))
height = float(input("키를 입력하세요"))
gender = int(input("male : 1  female : 2"))

#키를 사용자가 cm로 적었을 경우
if height > 100 :
    height = height / 100

#BMI 공식
bmi = weight / math.pow(height, 2)
print(bmi)

#남자일경우

if gender == 1:

   if bmi < 18.5 :
        input("저체중")
   elif 18.5 <= bmi <=22.9 :
        input("정상 체중")
   elif 23.0 <=bmi<=24.9 :
        input("과체중")
   elif 25.0<=bmi<=29.9 :
        input("비만")
   elif 29.9<bmi :
        input("고도 비만")

#여자일경우

if gender == 2 :
   if bmi < 13.5 :
        input("저체중")
   elif 13.5 <= bmi <=17.9 :
        input("정상 체중")
   elif 18.0 <=bmi<=19.9 :
        input("과체중")
   elif 20.0<=bmi<=24.9 :
        input("비만")
   elif 25.0<bmi :
        input("고도 비만")