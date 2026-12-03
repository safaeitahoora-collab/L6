# L6
# tamrin 1

zarf = calculator(num1=50, num2=100, op="+")
print(zarf)

for num in range(10, 51):
    if num % 2 == 0:
        continue
    else:
        print(num)



def odd_numbers():
    num = 10
    result = []

    while True:
        if num > 50:
            break
        if num % 2 != 0:
            result.append(num)

        num += 1

    return result


print(odd_numbers())

#tamrin 2
for i in range(20, 1, -1):
    print(i)


def reverse_count(num1=20, num2=1):
    result = []
    num = num1

    while True:

        result.append(num)
        num -= 1
    return result


print(reverse_count())

# tamrin 17
# [1,2,3,.....,20]

count = 1
while count <= 20:
    print(count)
    count += 1
=================================
# tamrin 17 taabe


def numbers_count():

    count = 1
    while count <= 20:
        print(count)
        count += 1

    return count


result = numbers_count()
print("result : ", result)


# tamrin 18


def custum_numbers(start, stop, step):

    count = start
    numbers = []

    while count < stop:
        numbers.append(count)
        count += step

    return numbers


result = custum_numbers(5, 10, 2)
print(result)
============================================
# tamrin 19

num = int(input("enter number : "))
count = 1
total = 0

while count <= num:
    total += count
    count += 1
print("total : ", total)



def majmo_adad(num):
    total = 0
    count = 1

    while count <= num:
        total += count
        count += 1

    return total


result = majmo_adad(5)
print(result)

========================================
# tamrin 20
number = int(input("enter number : "))

while number < 1 or number > 100:
    print("Not valid...try again!!")
    number = int(input("enter number : "))

print("Valid number ", number)

=========================================
#tabe 

def get_valid_number(num):
    number = int(input("enter number : "))

    while number < 1 or number > 100:
        print("Not valid...try again!!")
        number = int(input("enter number : "))

    return number


input_num = get_valid_number(35)
print(input_num)
=======================================
#ba while true

while True:
    num = int(input("enter number : "))

    if num < 1 or num > 100:
        print("Not valid...Try again!!!")
    else:
        print("Valid!")
        break
================================================
# tamrin 21
#ba while

total = 0

number = int(input("enter number : "))

while number != 0:
    total += number

    number = int(input("enter number : "))

print("total : ", total)
===========================================

# ba while True

total = 0

while True:
    number = int(input("enter number : "))

    if number == 0:
        break

    total += number

print("total : ", total)
======================================

#tabe ba while

def until_ziro_conditional():
    total = 0

    number = int(input("enter number : "))

    while number != 0:
        total += number

        number = int(input("enter number : "))

    return total


result = until_ziro_conditional()
print("result : ", result)

# tabe ba while True


def until_ziro_conditional():
    total = 0

    while True:
        number = int(input("enter number : "))

        if number == 0:
            break
        total += number

    return total


result = until_ziro_conditional()
print("result : ", result)
"""
