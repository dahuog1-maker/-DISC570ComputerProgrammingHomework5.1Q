# -DISC570ComputerProgrammingHomework5.1Q
question 1:
import math

def quadraticFormula1(a, b, c):
    d=b**2-4*a*c
    if d<0:
        return"no real root"
    return (-b + math.sqrt(b**2 - 4*a*c)) / (2*a)

def quadraticFormula2(a, b, c):
    d=b**2-4*a*c
    if d<0:
        return"no real root"

    return (-b - math.sqrt(b**2 - 4*a*c)) / (2*a)

a=float(input("what is ur a"))
b=float(input("what is ur b"))
c=float(input("what is ur c"))

print("first root",quadraticFormula1(a, b, c))
print("second root",quadraticFormula2(a, b, c))

question 2:
def errorcode(x)
    match x:
        case 404:
            return "Not Found"
        case 500:
            return "Internal Server Error"
        case 401:
            return "Unauthorized"
        case 400:
            return "Bad Request"
        case 403:
            return "Forbidden"
        case 501:
            return "Not Implemented"
        case 502:
            return "service temporarily overloaded"
x=int(input("Enter the error code: "))
print(errorcode(x))
