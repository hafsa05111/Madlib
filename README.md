import random

# create dictionary to count results
frequency = {i: 0 for i in range(1, 7)}

for _ in range(1000):
    dice = random.randint(1, 6)
    frequency[dice] += 1

print("Dice roll frequencies after 1000 rolls:")
for number, count in frequency.items():
    print(number, "appeared", count, "times")
