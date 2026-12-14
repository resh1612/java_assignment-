# java_assignment-

# **1. Conditional Statements**

### **1. Electricity Bill Calculator**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int bill;

        if (n <= 100)
            bill = n * 2;
        else if (n <= 200)
            bill = 200 + (n - 100) * 3;
        else
            bill = 500 + (n - 200) * 5;

        System.out.println("Electricity Bill: Rs. " + bill);
    }
}
```


### **2. Student Grade Calculator**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();
        int d = sc.nextInt();
        int e = sc.nextInt();

        int total = a + b + c + d + e;
        int avg = total / 5;
        String grade;

        if (a < 35 || b < 35 || c < 35 || d < 35 || e < 35)
            grade = "Fail";
        else if (avg >= 90)
            grade = "A";
        else if (avg >= 80)
            grade = "B";
        else if (avg >= 70)
            grade = "C";
        else if (avg >= 50)
            grade = "D";
        else
            grade = "Fail";

        System.out.println("Total: " + total);
        System.out.println("Average: " + avg);
        System.out.println("Grade: " + grade);
        System.out.println("Result: " + (grade.equals("Fail") ? "Fail" : "Pass"));
    }
}
```

### **3. Three Number Comparison**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        int max = a;
        int min = a;

        if (b > max)
            max = b;
        if (c > max)
            max = c;

        if (b < min)
            min = b;
        if (c < min)
            min = c;

        System.out.println("Largest: " + max);
        System.out.println("Smallest: " + min);
    }
}
```

### **4. ATM Withdrawal Validation**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int balance = 10000;
        int n = sc.nextInt();

        if (n <= 0)
            System.out.println("Invalid Amount");
        else if (n % 100 != 0)
            System.out.println("Enter multiples of 100");
        else if (n > balance)
            System.out.println("Insufficient Balance");
        else {
            balance = balance - n;
            System.out.println("Withdrawal Successful");
            System.out.println("Remaining Balance: " + balance);
        }
    }
}
```

### **5. Triangle Type Checker**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        if (a + b > c && a + c > b && b + c > a) {
            System.out.println("Valid Triangle");

            if (a == b && b == c)
                System.out.println("Type: Equilateral");
            else if (a == b || b == c || a == c)
                System.out.println("Type: Isosceles");
            else
                System.out.println("Type: Scalene");
        } else {
            System.out.println("Invalid Triangle");
        }
    }
}
```

# **2. Loops**

### **6. Prime Number Checker**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int count = 0;

        for (int i = 1; i <= n; i++) {
            if (n % i == 0)
                count++;
        }

        if (count == 2)
            System.out.println(n + " is a Prime Number");
        else
            System.out.println(n + " is not a Prime Number");
    }
}
```

### **7. Armstrong Number**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int temp = n;
        int sum = 0;
        int count = 0;

        int t = n;

        while (t > 0) {
            count++;
            t = t / 10;
        }

        while (n > 0) {
            int d = n % 10;
            int p = 1;

            for (int i = 1; i <= count; i++)
                p = p * d;

            sum = sum + p;
            n = n / 10;
        }

        if (sum == temp)
            System.out.println(temp + " is an Armstrong Number");
        else
            System.out.println(temp + " is not an Armstrong Number");
    }
}
```

### **8. Palindrome Number**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int temp = n;
        int rev = 0;

        while (n > 0) {
            int d = n % 10;
            rev = rev * 10 + d;
            n = n / 10;
        }

        System.out.println("Reverse: " + rev);

        if (temp == rev)
            System.out.println("Palindrome: Yes");
        else
            System.out.println("Palindrome: No");
    }
}
```

### **9. Number Pattern**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print(j);
            }
            System.out.println();
        }
    }
}
```

### **10. Strong Number Checker**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int temp = n;
        int sum = 0;

        while (n > 0) {
            int d = n % 10;
            int fact = 1;

            for (int i = 1; i <= d; i++)
                fact = fact * i;

            sum = sum + fact;
            n = n / 10;
        }

        if (sum == temp)
            System.out.println(temp + " is a Strong Number");
        else
            System.out.println(temp + " is not a Strong Number");
    }
}
```

# **3. Methods**

### **11. Calculator Using Methods**

```
import java.util.Scanner;

class Main {
    static int add(int a, int b) {
        return a + b;
    }

    static int sub(int a, int b) {
        return a - b;
    }

    static int mul(int a, int b) {
        return a * b;
    }

    static void div(int a, int b) {
        if (b == 0)
            System.out.println("Cannot divide by zero");
        else
            System.out.println("Division: " + (a / b));
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();

        System.out.println("Addition: " + add(a, b));
        System.out.println("Subtraction: " + sub(a, b));
        System.out.println("Multiplication: " + mul(a, b));
        div(a, b);
    }
}
```

### **12. Factorial Using Method**

```
import java.util.Scanner;

class Main {
    static int fact(int n) {
        int f = 1;

        for (int i = 1; i <= n; i++)
            f = f * i;

        return f;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        System.out.println("Factorial: " + fact(n));
    }
}
```

### **13. Prime Numbers Using Method**

```
class Main {
    static boolean prime(int n) {
        if (n < 2)
            return false;

        for (int i = 2; i < n; i++) {
            if (n % i == 0)
                return false;
        }

        return true;
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 100; i++) {
            if (prime(i))
                System.out.print(i + " ");
        }
    }
}
```

### **14. Palindrome String Using Method**

```
import java.util.Scanner;

class Main {
    static boolean check(String s) {
        String rev = "";

        for (int i = s.length() - 1; i >= 0; i--)
            rev = rev + s.charAt(i);

        return s.equals(rev);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        if (check(s))
            System.out.println("Palindrome String");
        else
            System.out.println("Not a Palindrome String");
    }
}
```

### **15. Student Result Using Methods**

```
import java.util.Scanner;

class Main {
    static int total(int a, int b, int c, int d, int e) {
        return a + b + c + d + e;
    }

    static int avg(int t) {
        return t / 5;
    }

    static String grade(int a) {
        if (a >= 90)
            return "A";
        else if (a >= 80)
            return "B";
        else if (a >= 70)
            return "C";
        else if (a >= 50)
            return "D";
        else
            return "Fail";
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();
        int d = sc.nextInt();
        int e = sc.nextInt();

        int t = total(a, b, c, d, e);
        int av = avg(t);

        System.out.println("Total: " + t);
        System.out.println("Average: " + av);

        if (a < 35 || b < 35 || c < 35 || d < 35 || e < 35)
            System.out.println("Grade: Fail");
        else
            System.out.println("Grade: " + grade(av));
    }
}
```

# **4. Arrays**

### **16. Largest and Second Largest**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] a = new int[n];

        for (int i = 0; i < n; i++)
            a[i] = sc.nextInt();

        int max = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int i = 0; i < n; i++) {
            if (a[i] > max) {
                second = max;
                max = a[i];
            } else if (a[i] > second && a[i] != max) {
                second = a[i];
            }
        }

        System.out.println("Largest: " + max);
        System.out.println("Second Largest: " + second);
    }
}
```

### **17. Array Sorting**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] a = new int[n];

        for (int i = 0; i < n; i++)
            a[i] = sc.nextInt();

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (a[i] > a[j]) {
                    int t = a[i];
                    a[i] = a[j];
                    a[j] = t;
                }
            }
        }

        for (int i = 0; i < n; i++)
            System.out.print(a[i] + " ");
    }
}
```

### **18. Remove Duplicate Elements**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] a = new int[n];

        for (int i = 0; i < n; i++)
            a[i] = sc.nextInt();

        for (int i = 0; i < n; i++) {
            boolean found = false;

            for (int j = 0; j < i; j++) {
                if (a[i] == a[j])
                    found = true;
            }

            if (!found)
                System.out.print(a[i] + " ");
        }
    }
}
```

### **19. Frequency Counter**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] a = new int[n];
        boolean[] seen = new boolean[n];

        for (int i = 0; i < n; i++)
            a[i] = sc.nextInt();

        for (int i = 0; i < n; i++) {
            if (!seen[i]) {
                int count = 1;

                for (int j = i + 1; j < n; j++) {
                    if (a[i] == a[j]) {
                        count++;
                        seen[j] = true;
                    }
                }

                System.out.println(a[i] + " -> " + count + " times");
            }
        }
    }
}
```

### **20. Matrix Addition and Multiplication**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int[][] a = new int[2][2];
        int[][] b = new int[2][2];
        int[][] sum = new int[2][2];
        int[][] mul = new int[2][2];

        for (int i = 0; i < 2; i++)
            for (int j = 0; j < 2; j++)
                a[i][j] = sc.nextInt();

        for (int i = 0; i < 2; i++)
            for (int j = 0; j < 2; j++)
                b[i][j] = sc.nextInt();

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                sum[i][j] = a[i][j] + b[i][j];

                for (int k = 0; k < 2; k++)
                    mul[i][j] += a[i][k] * b[k][j];
            }
        }

        System.out.println("Addition:");
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++)
                System.out.print(sum[i][j] + " ");
            System.out.println();
        }

        System.out.println("Multiplication:");
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++)
                System.out.print(mul[i][j] + " ");
            System.out.println();
        }
    }
}
```

# **5. Strings**

### **21. Character Frequency**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        for (int i = 0; i < s.length(); i++) {
            boolean found = false;

            for (int j = 0; j < i; j++) {
                if (s.charAt(i) == s.charAt(j))
                    found = true;
            }

            if (!found) {
                int count = 0;

                for (int j = 0; j < s.length(); j++) {
                    if (s.charAt(i) == s.charAt(j))
                        count++;
                }

                System.out.println(s.charAt(i) + " = " + count);
            }
        }
    }
}
```

### **22. Reverse Words**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        String[] a = s.split(" ");

        for (int i = a.length - 1; i >= 0; i--)
            System.out.print(a[i] + " ");
    }
}
```

### **23. Vowel and Consonant Counter**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        int v = 0, c = 0, d = 0, sp = 0;

        for (int i = 0; i < s.length(); i++) {
            char ch = Character.toLowerCase(s.charAt(i));

            if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u')
                v++;
            else if (ch >= 'a' && ch <= 'z')
                c++;
            else if (ch >= '0' && ch <= '9')
                d++;
            else if (ch == ' ')
                sp++;
        }

        System.out.println("Vowels: " + v);
        System.out.println("Consonants: " + c);
        System.out.println("Digits: " + d);
        System.out.println("Spaces: " + sp);
    }
}
```

### **24. Anagram Checker**

```
import java.util.Scanner;
import java.util.Arrays;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String a = sc.nextLine().replace(" ", "").toLowerCase();
        String b = sc.nextLine().replace(" ", "").toLowerCase();

        char[] x = a.toCharArray();
        char[] y = b.toCharArray();

        Arrays.sort(x);
        Arrays.sort(y);

        if (Arrays.equals(x, y))
            System.out.println("Both strings are Anagrams");
        else
            System.out.println("Not Anagrams");
    }
}
```

### **25. Longest Word Finder**

```
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.nextLine();

        String[] a = s.split(" ");
        String max = "";

        for (int i = 0; i < a.length; i++) {
            if (a[i].length() > max.length())
                max = a[i];
        }

        System.out.println("Longest Word: " + max);
        System.out.println("Length: " + max.length());
    }
}
```

# **6. Classes and Objects**

### **26. Employee Management**

```
class Employee {
    String name;
    int id;
    double salary;

    void display() {
        System.out.println("Name: " + name);
        System.out.println("ID: " + id);
        System.out.println("Salary: " + salary);
    }
}

class Main {
    public static void main(String[] args) {
        Employee e1 = new Employee();
        Employee e2 = new Employee();
        Employee e3 = new Employee();

        e1.name = "Arun";
        e1.id = 101;
        e1.salary = 18000;

        e2.name = "Kumar";
        e2.id = 102;
        e2.salary = 22000;

        e3.name = "Ravi";
        e3.id = 103;
        e3.salary = 25000;

        e1.display();
        e2.display();
        e3.display();
    }
}
```

### **27. Rectangle Calculator**

```
import java.util.Scanner;

class Rectangle {
    int l, b;

    int area() {
        return l * b;
    }

    int perimeter() {
        return 2 * (l + b);
    }
}

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Rectangle r = new Rectangle();

        r.l = sc.nextInt();
        r.b = sc.nextInt();

        System.out.println("Area: " + r.area());
        System.out.println("Perimeter: " + r.perimeter());
    }
}
```

### **28. Car Details**

```
class Car {
    String brand, model;
    int price;

    void display() {
        System.out.println(brand + " " + model + " " + price);
    }
}

class Main {
    public static void main(String[] args) {
        Car c1 = new Car();
        Car c2 = new Car();
        Car c3 = new Car();

        c1.brand = "Toyota";
        c1.model = "Innova";
        c1.price = 1500000;

        c2.brand = "Hyundai";
        c2.model = "i20";
        c2.price = 900000;

        c3.brand = "Honda";
        c3.model = "City";
        c3.price = 1400000;

        c1.display();
        c2.display();
        c3.display();

        Car max = c1;

        if (c2.price > max.price)
            max = c2;

        if (c3.price > max.price)
            max = c3;

        System.out.println("Highest Priced Car:");
        max.display();
    }
}
```

### **29. Product Management**

```
class Product {
    String name;
    int id, price, qty;

    void display() {
        System.out.println("Product: " + name);
        System.out.println("ID: " + id);
        System.out.println("Product Value: " + (price * qty));
    }
}

class Main {
    public static void main(String[] args) {
        Product p1 = new Product();
        Product p2 = new Product();
        Product p3 = new Product();

        p1.name = "Pen";
        p1.id = 101;
        p1.price = 10;
        p1.qty = 5;

        p2.name = "Book";
        p2.id = 102;
        p2.price = 50;
        p2.qty = 3;

        p3.name = "Bag";
        p3.id = 103;
        p3.price = 500;
        p3.qty = 2;

        p1.display();
        p2.display();
        p3.display();
    }
}
```

### **30. Library Book Management**

```
class Book {
    String title, author;
    int id;
    boolean available = true;

    void issue() {
        if (available) {
            available = false;
            System.out.println("Book Issued Successfully");
        } else {
            System.out.println("Book Already Issued");
        }
    }

    void returnBook() {
        if (!available) {
            available = true;
            System.out.println("Book Returned Successfully");
        } else {
            System.out.println("Book Already Available");
        }
    }

    void display() {
        System.out.println("Availability: " + (available ? "Yes" : "No"));
    }
}

class Main {
    public static void main(String[] args) {
        Book b = new Book();

        b.title = "Java";
        b.author = "James";
        b.id = 101;

        b.issue();
        b.returnBook();
        b.display();
    }
}
```

# **7. Encapsulation**

### **31. Student Marks Protection**

```
class Student {
    private int mark;
    String name;

    void setMark(int m) {
        if (m >= 0 && m <= 100)
            mark = m;
        else
            System.out.println("Invalid Mark");
    }

    void display() {
        System.out.println("Student Name: " + name);
        System.out.println("Student Mark: " + mark);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student();

        s.name = "Arun";
        s.setMark(85);
        s.display();
    }
}
```

### **32. Employee Salary Management**

```
class Employee {
    private double salary;
    String name;

    void setSalary(double s) {
        if (s > 0)
            salary = s;
        else
            System.out.println("Invalid Salary");
    }

    void display() {
        System.out.println("Employee: " + name);
        System.out.println("Salary: " + salary);
    }
}

class Main {
    public static void main(String[] args) {
        Employee e = new Employee();

        e.name = "Priya";
        e.setSalary(25000);
        e.display();
    }
}
```

### **33. Mobile Battery Management**

```
class Mobile {
    private int battery;

    void charge(int b) {
        if (b >= 0 && b <= 100)
            battery = b;
        else
            System.out.println("Invalid Battery Level");
    }

    void display() {
        System.out.println("Battery Level: " + battery + "%");
    }
}

class Main {
    public static void main(String[] args) {
        Mobile m = new Mobile();

        m.charge(75);
        m.charge(100);
        m.display();
    }
}
```

### **34. Product Price Management**

```
class Product {
    private int price;
    String name;

    void setPrice(int p) {
        if (p > 0)
            price = p;
        else
            System.out.println("Invalid Price");
    }

    void display() {
        System.out.println("Product: " + name);
        System.out.println("Price: " + price);
    }
}

class Main {
    public static void main(String[] args) {
        Product p = new Product();

        p.name = "Keyboard";
        p.setPrice(1200);
        p.display();
    }
}
```

### **35. Voting Eligibility System**

```
class Voter {
    private int age;
    String name;

    void setAge(int a) {
        if (a >= 0)
            age = a;
        else
            System.out.println("Invalid Age");
    }

    void display() {
        System.out.println("Voter Name: " + name);
        System.out.println("Age: " + age);

        if (age >= 18)
            System.out.println("Eligible to Vote: Yes");
        else
            System.out.println("Eligible to Vote: No");
    }
}

class Main {
    public static void main(String[] args) {
        Voter v = new Voter();

        v.name = "Arun";
        v.setAge(20);
        v.display();
    }
}
```
