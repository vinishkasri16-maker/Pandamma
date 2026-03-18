# Pandamma
<!DOCTYPE html>
<html>
<head>
    <title>Pandamma | Portfolio</title>
    <style>
        body {
            margin: 0;
            font-family: Arial;
            background: #f5f6fa;
        }

        nav {
            background: #6c63ff;
            padding: 15px;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 15px;
            text-decoration: none;
            font-weight: bold;
        }

        header {
            text-align: center;
            padding: 40px;
            background: linear-gradient(to right, #6c63ff, #8e7dff);
            color: white;
        }

        section {
            margin: 20px;
            padding: 20px;
            background: white;
            border-radius: 10px;
        }

        h2 {
            color: #6c63ff;
        }

        .project {
            margin-bottom: 20px;
            padding: 10px;
            border-left: 5px solid #6c63ff;
            background: #f9f9ff;
        }

        pre {
            background: #eee;
            padding: 10px;
            overflow-x: auto;
        }

        footer {
            text-align: center;
            padding: 15px;
            background: #6c63ff;
            color: white;
        }
    </style>
</head>

<body>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
</nav>

<header id="home">
    <h1>Pandamma</h1>
    <p>Class 11 Student</p>
</header>

<section id="about">
    <h2>About Me</h2>
    <p>Hi! I am Pandamma, a Class 11 student.</p>
    <p>Hobbies: Eating (Tinadam), Sleeping (Padukovadam)</p>
</section>

<section id="projects">
    <h2>My Projects</h2>

    <div class="project"><h3>1. Simple Calculator</h3><pre>a=int(input("enter first number:"))
b=int(input("enter second number:"))
print("addition=",a+b)
print("subtraction=",a-b)
print("multiplication=",a*b)
print("division=",a/b)
print("modulus=",a%b)
print("floor division=",a//b)</pre></div>

    <div class="project"><h3>2. Leap Year</h3><pre>year=int(input("Enter year: "))
if year%4==0:
 print("Leap year")
else:
 print("Not leap year")</pre></div>

    <div class="project"><h3>3. N Natural Numbers</h3><pre>n=int(input("Enter N: "))
for i in range(1,n+1):
 print(i)</pre></div>

    <div class="project"><h3>4. Factorial</h3><pre>num=int(input("Enter number: "))
fact=1
for i in range(1,num+1):
 fact=fact*i
print(fact)</pre></div>

    <div class="project"><h3>5. Star Pattern</h3><pre>n=int(input("Enter N: "))
for i in range(1,n+1):
 print(" "*(n-i)+"* "*i)</pre></div>

    <div class="project"><h3>6. Palindrome</h3><pre>num=int(input("Enter number: "))
temp=num
rev=0
while num>0:
 digit=num%10
 rev=rev*10+digit
 num=num//10
if temp==rev:
 print("Palindrome")</pre></div>

    <div class="project"><h3>7. Prime Number</h3><pre>num=int(input("Enter number: "))
for i in range(2,num):
 if num%i==0:
  print("Not Prime")
  break
else:
 print("Prime")</pre></div>

    <div class="project"><h3>8. Perfect Number</h3><pre>num=int(input("Enter number: "))
sum=0
for i in range(1,num):
 if num%i==0:
  sum+=i
if sum==num:
 print("Perfect")</pre></div>

    <div class="project"><h3>9. First N Primes</h3><pre>n=int(input("Enter N: "))
count=0
num=2
while count<n:
 prime=True
 for i in range(2,num):
  if num%i==0:
   prime=False
   break
 if prime:
  print(num)
  count+=1
 num+=1</pre></div>

    <div class="project"><h3>10. Count Characters</h3><pre>s=input("Enter string: ")
l=u=d=spl=0
for ch in s:
 if ch.islower(): l+=1
 elif ch.isupper(): u+=1
 elif ch.isdigit(): d+=1
 else: spl+=1
print(l,u,d,spl)</pre></div>

    <div class="project"><h3>11. Substring Index</h3><pre>s=input("Enter string: ")
sub=input("Enter substring: ")
for i in range(len(s)-len(sub)+1):
 if s[i:i+len(sub)]==sub:
  print(i)
  break</pre></div>

    <div class="project"><h3>12. Frequency List</h3><pre>list1=[10,20,20,30,30,30]
for i in list1:
 print(i,list1.count(i))</pre></div>

    <div class="project"><h3>13. Median</h3><pre>t=(7,2,5,1,9)
l=list(t)
l.sort()
print(l[len(l)//2])</pre></div>

    <div class="project"><h3>14. Merge Tuples</h3><pre>t1=(1,2,3)
t2=(4,5,6)
print(t1+t2)</pre></div>

    <div class="project"><h3>15. Dictionary Colors</h3><pre>n=int(input("Enter n: "))
d={}
for i in range(n):
 name=input()
 d[name]=name[0]
print(d)</pre></div>

</section>

<footer>
    <p>© 2026 Pandamma</p>
</footer>

</body>
</html>
