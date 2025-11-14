# square
HOW TO CREAT A SQUARE USING THIS "#" BY PYTHON
def main():
    x = number()
    print_square(x)

def number()
    while True: 
      try:
        x = int(input("Enter x as an integer: "))
      except ValueError:
        print("x is not an integer!")
      else:
          return x
    
def print_square(x):
    for i in range(x):
        for j in range(x);
            print("#", end="")
        print()
