# program-to-calculate-the-mean-of-the-numbers-in-a-tuple
tpl = eval(input("Enter Tuple : "))

length = len(tpl)
sum = 0

for i in range(0, length):
    sum = sum + tpl[i]

mean = sum / length

print("Given tuple is :", tpl)
print("The Mean of given tuple is :", mean)
