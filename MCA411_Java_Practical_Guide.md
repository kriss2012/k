# MCA-411 Object Oriented Programming Using Java
## NetBeans Practical Guide: Step-by-Step with Full Code

Your 5 question papers (Internal Practical, Max 20 marks, 2 hrs) are built from Assignments 1 to 6. Each paper has one console program (10 marks) and one GUI program (10 marks).

| Paper | Q1 (Console, CO1) | Q2 (GUI, CO2) | Programs |
|---|---|---|---|
| A | String operations (String + StringBuffer) | GUI to draw 2D shapes with colors | 2 + 5 |
| B | Arithmetic and logical operators | GUI for text font, size, color | 1 + 6 |
| C | Inheritance and inner classes | Frames with 2D shapes, colors, fonts | 3 + 4 + 5 + 6 |
| D | Inner classes and static fields | Frames to draw ellipse, rectangle, line | 3 + 5 |
| E | Inheritance and polymorphism | GUI for colors and font styles | 4 + 6 |

---

## 0. One-time setup in NetBeans

1. Open **NetBeans** > **File > New Project**.
2. Category: **Java with Ant** (or **Java**) > Project: **Java Application** > **Next**.
3. Project Name: `Assignment1` (use a new project per program, e.g. Assignment2). Tick **Create Main Class** and edit the name to `assignment1.Assignment1` > **Finish**.
4. Delete the auto-generated code in the editor and paste the code from this guide.
5. Run with **Shift + F6** (Run File) or **F6** (Run Project). Output appears in the **Output** window at the bottom.

**Package rule:** the first line `package assignmentX;` must match the package NetBeans created. If you get a "package does not match" error, delete that line or rename the package.

**For GUI programs (5 and 6),** this guide gives two ways:
- **Method A (Recommended):** pure code, one file. Easy to type and it works every time.
- **Method B:** NetBeans drag and drop GUI builder, as in your lab PDF. Steps are given, and the PDF has the generated code.

---

# PROGRAM 1: Program structure with arithmetic and logical operators (Paper B Q1)

**Steps**
1. New Project > Java Application > name `Assignment1`.
2. Paste the code below into `Assignment1.java`.
3. Press **Shift + F6**.

```java
package assignment1;

public class Assignment1
{
    public static void main(String[] args)
    {
        // Variable initialization
        int num1 = 20, num2 = 10;
        int sum, diff, multi, mod;
        float div;

        System.out.println("num1 = " + num1);
        System.out.println("num2 = " + num2);

        // Arithmetic operators
        sum = num1 + num2;
        System.out.println("The sum   = " + sum);

        diff = num1 - num2;
        System.out.println("The diff  = " + diff);

        multi = num1 * num2;
        System.out.println("The multi = " + multi);

        div = (float) num1 / num2;   // cast to float for exact division
        System.out.println("The div   = " + div);

        mod = num1 % num2;
        System.out.println("The mod   = " + mod);

        // Logical operators
        if ((num1 == 20) && (num2 == 10))
            System.out.println("AND: Both True");
        else
            System.out.println("AND: Both Not True");

        if ((num1 == 20) || (num2 == 99))
            System.out.println("OR: At least one True");

        System.out.println("NOT: " + !(num1 > num2));
    }
}
```

**Expected output**
```
num1 = 20
num2 = 10
The sum   = 30
The diff  = 10
The multi = 200
The div   = 2.0
The mod   = 0
AND: Both True
OR: At least one True
NOT: false
```

---

# PROGRAM 2: String operations using String and StringBuffer (Paper A Q1)

**Steps**
1. New Project > Java Application > name `Assignment2`.
2. Paste the code below.
3. Run with **Shift + F6**, then type the inputs in the **Output** window (click inside it first and press Enter after each value).

This version uses `Scanner`. The original `DataInputStream.readLine()` is deprecated.

```java
package assignment2;

import java.util.Scanner;

public class Assignment2
{
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);

        // ---------- String class ----------
        System.out.println("Enter the 1st String: ");
        String s = sc.nextLine();

        System.out.println("Length of string is " + s.length());
        System.out.println("String in upper case: " + s.toUpperCase());
        System.out.println("String in lower case: " + s.toLowerCase());
        System.out.println("Char at index 3 is " + s.charAt(3));
        System.out.println("Replaced string (a->b): " + s.replace('a', 'b'));
        System.out.println("Substring from index 2 to 5: " + s.substring(2, 5));

        System.out.println("Enter the character to find index: ");
        String s2 = sc.nextLine();
        System.out.println("Index of char is " + s.indexOf(s2));

        System.out.println("Enter the character to find last index: ");
        String s3 = sc.nextLine();
        System.out.println("Last index of char is " + s.lastIndexOf(s3));

        System.out.println("Enter the 2nd String: ");
        String s1 = sc.nextLine();
        System.out.println("Concatenated string is " + s.concat(s1));

        if (s.equals(s1))
            System.out.println("Strings are equal");
        else
            System.out.println("Strings are not equal");

        // ---------- StringBuffer class ----------
        StringBuffer sf = new StringBuffer("Coding Atharva");
        System.out.println("\nString   = " + sf);
        System.out.println("Length   = " + sf.length());
        System.out.println("Capacity = " + sf.capacity());

        sf.setLength(6);
        System.out.println("After setLength(6): " + sf);

        sf.setCharAt(0, 'K');
        System.out.println("After setCharAt   : " + sf);
        sf.setCharAt(0, 'C');

        sf.append(7);
        System.out.println("After append(7)   : " + sf);

        sf.insert(6, " Atharva");
        System.out.println("After insert      : " + sf);

        sf.reverse();
        System.out.println("After reverse     : " + sf);

        sc.close();
    }
}
```

**Sample run**
Input: `manojkumar`, `a`, `a`, `sonawane`
```
Length of string is 10
String in upper case: MANOJKUMAR
Char at index 3 is o
Replaced string (a->b): mbnojkumbr
Substring from index 2 to 5: noj
Index of char is 1
Last index of char is 8
Concatenated string is manojkumarsonawane
Strings are not equal
...
After reverse     : 7avrahtA gnidoC
```

---

# PROGRAM 3: Inner class and static fields (Papers C, D Q1)

**Steps**
1. New Project > Java Application > name `Assignment3`.
2. Paste the code below and run.

```java
package assignment3;

class Outer
{
    int outer_x = 100;          // instance variable
    static int count = 0;       // static: shared by all objects, one copy only

    Outer()
    {
        count++;                // increments on every object creation
        System.out.println("Object created, count = " + count);
    }

    void test()
    {
        Inner inner = new Inner();   // object of the inner class
        inner.display();
    }

    // Inner class (can access members of Outer directly)
    class Inner
    {
        void display()
        {
            System.out.println("display: outer_x = " + outer_x);
        }
    }
}

public class Assignment3
{
    public static void main(String[] args)
    {
        Outer outer = new Outer();
        outer.test();

        Outer o1 = new Outer();
        Outer o2 = new Outer();
        Outer o3 = new Outer();

        // Another way to create an inner class object
        Outer.Inner in = o1.new Inner();
        in.display();

        System.out.println("Total objects (static count) = " + Outer.count);
    }
}
```

**Expected output**
```
Object created, count = 1
display: outer_x = 100
Object created, count = 2
Object created, count = 3
Object created, count = 4
display: outer_x = 100
Total objects (static count) = 4
```

---

# PROGRAM 4: Inheritance and polymorphism (Papers C, E Q1)

**Steps**
1. New Project > Java Application > name `Assignment4`.
2. Paste the code below and run.

```java
package assignment4;

class Animal
{
    public void move()
    {
        System.out.println("Animals can move");
    }
}

class Dog extends Animal          // INHERITANCE
{
    // Method OVERRIDING (runtime polymorphism)
    @Override
    public void move()
    {
        System.out.println("Dogs can walk and run");
    }

    // Method OVERLOADING (compile-time polymorphism)
    void add(int a, int b)
    {
        System.out.println("Sum = " + (a + b));
    }

    void add(int a, int b, int c)
    {
        System.out.println("Sum = " + (a + b + c));
    }
}

public class Assignment4
{
    public static void main(String[] args)
    {
        Animal a = new Animal();
        Animal b = new Dog();     // parent reference, child object

        a.move();                 // Animals can move
        b.move();                 // Dogs can walk and run (decided at runtime)

        Dog d = new Dog();
        d.add(10, 20);            // calls 2-argument version
        d.add(10, 20, 30);        // calls 3-argument version
    }
}
```

**Expected output**
```
Animals can move
Dogs can walk and run
Sum = 30
Sum = 60
```

**For Paper C ("inheritance and inner classes together")**, add this to `Assignment4` as a combined demo:

```java
package assignment4;

class Vehicle
{
    String brand = "Generic";
    void start() { System.out.println(brand + " vehicle started"); }
}

class Car extends Vehicle
{
    Car() { brand = "Toyota"; }

    // Inner class inside the child class
    class Engine
    {
        void run() { System.out.println(brand + " engine running"); }
    }

    @Override
    void start()
    {
        super.start();               // reuse code of parent (code reusability)
        new Engine().run();          // use inner class
    }
}

public class Assignment4B
{
    public static void main(String[] args)
    {
        Car c = new Car();
        c.start();
    }
}
```

Output:
```
Toyota vehicle started
Toyota engine running
```

---

# PROGRAM 5: 2D shapes on frames (Papers A, C, D Q2)

## Method A: Pure code (recommended)

Shapes stay on the screen and are redrawn properly, because they are drawn inside `paintComponent`.

**Steps**
1. New Project > Java Application > name `Assignment5`.
2. Paste the code below.
3. Run (**Shift + F6**). Click a color, then click Rectangle / Ellipse / Line.

```java
package assignment5;

import javax.swing.*;
import java.awt.*;
import java.awt.geom.*;
import java.util.ArrayList;

public class Assignment5 extends JFrame
{
    private final DrawPanel panel = new DrawPanel();
    private Color currentColor = Color.ORANGE;
    private int offset = 0;     // moves each new shape so they do not overlap

    public Assignment5()
    {
        setTitle("2D Shapes with Colors");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        // ----- Control panel (top) -----
        JPanel controls = new JPanel();

        JButton btnRect    = new JButton("Rectangle");
        JButton btnEllipse = new JButton("Ellipse");
        JButton btnLine    = new JButton("Line");
        JButton btnClear   = new JButton("Clear");

        String[] names = {"Orange", "Cyan", "Magenta", "Red", "Green", "Blue", "Black"};
        JComboBox<String> colorBox = new JComboBox<>(names);

        controls.add(new JLabel("Color:"));
        controls.add(colorBox);
        controls.add(btnRect);
        controls.add(btnEllipse);
        controls.add(btnLine);
        controls.add(btnClear);

        add(controls, BorderLayout.NORTH);
        add(panel, BorderLayout.CENTER);

        // ----- Events -----
        colorBox.addActionListener(e -> {
            switch ((String) colorBox.getSelectedItem())
            {
                case "Orange":  currentColor = Color.ORANGE;  break;
                case "Cyan":    currentColor = Color.CYAN;    break;
                case "Magenta": currentColor = Color.MAGENTA; break;
                case "Red":     currentColor = Color.RED;     break;
                case "Green":   currentColor = Color.GREEN;   break;
                case "Blue":    currentColor = Color.BLUE;    break;
                default:        currentColor = Color.BLACK;
            }
        });

        btnRect.addActionListener(e -> {
            panel.addShape(new Rectangle2D.Double(50 + offset, 60 + offset, 150, 100), currentColor);
            offset += 25;
        });

        btnEllipse.addActionListener(e -> {
            panel.addShape(new Ellipse2D.Double(300 + offset, 80 + offset, 160, 100), currentColor);
            offset += 25;
        });

        btnLine.addActionListener(e -> {
            panel.addShape(new Line2D.Double(50, 50 + offset, 700, 400 + offset), currentColor);
            offset += 25;
        });

        btnClear.addActionListener(e -> {
            panel.clear();
            offset = 0;
        });
    }

    // Panel that stores and paints shapes
    static class DrawPanel extends JPanel
    {
        private final ArrayList<Shape> shapes = new ArrayList<>();
        private final ArrayList<Color> colors = new ArrayList<>();

        void addShape(Shape s, Color c)
        {
            shapes.add(s);
            colors.add(c);
            repaint();
        }

        void clear()
        {
            shapes.clear();
            colors.clear();
            repaint();
        }

        @Override
        protected void paintComponent(Graphics g)
        {
            super.paintComponent(g);
            Graphics2D g2 = (Graphics2D) g;
            g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                                RenderingHints.VALUE_ANTIALIAS_ON);
            for (int i = 0; i < shapes.size(); i++)
            {
                g2.setPaint(colors.get(i));
                Shape s = shapes.get(i);
                if (s instanceof Line2D)
                {
                    g2.setStroke(new BasicStroke(3));
                    g2.draw(s);                 // lines are drawn
                }
                else
                {
                    g2.fill(s);                 // rectangle/ellipse are filled
                }
            }
        }
    }

    public static void main(String[] args)
    {
        SwingUtilities.invokeLater(() -> new Assignment5().setVisible(true));
    }
}
```

## Method B: NetBeans GUI builder (as in your lab PDF)

1. Right-click the **package** > **New > JFrame Form** > name `NewJFrame`.
2. From the **Palette** (right side), drag a **JPanel** onto the frame and stretch it.
3. Drag **3 JButtons** onto the JPanel.
4. Right-click each button > **Edit Text**: `Rectangle`, `Ellipse`, `Line`.
5. Right-click each button > **Events > Action > actionPerformed**. NetBeans opens the code view.
6. Add `import java.awt.*;` and `import java.awt.geom.*;` at the top.
7. Paste the code inside each generated method:

```java
// Rectangle button
private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {
    Graphics2D g2 = (Graphics2D) jPanel1.getGraphics();
    g2.setPaint(Color.ORANGE);
    Rectangle2D rect = new Rectangle2D.Double(100, 100, 100, 200); // x, y, WIDTH, HEIGHT
    g2.fill(rect);
}

// Ellipse button
private void jButton2ActionPerformed(java.awt.event.ActionEvent evt) {
    Graphics2D g2 = (Graphics2D) jPanel1.getGraphics();
    g2.setPaint(Color.CYAN);
    Ellipse2D ellipse = new Ellipse2D.Double(300, 100, 60, 80);
    g2.fill(ellipse);
}

// Line button
private void jButton4ActionPerformed(java.awt.event.ActionEvent evt) {
    Graphics2D g2 = (Graphics2D) jPanel1.getGraphics();
    g2.setPaint(Color.MAGENTA);
    Line2D line = new Line2D.Double(50, 60, 600, 600);
    g2.draw(line);
}
```

8. Run with **Shift + F6**.

> Note: the PDF used `Rectangle2D.Double(leftx, topy, leftx+width, topy+height)`. The 3rd and 4th arguments are **width and height**, so adding `leftx`/`topy` makes the rectangle bigger than intended. The code above fixes that. Also, shapes drawn with `getGraphics()` disappear if the window is resized or minimized. Method A avoids that.

---

# PROGRAM 6: Colors and fonts (Papers B, C, E Q2)

## Method A: Pure code (recommended)

The user can change text, font family, size, style and color, and also see all system fonts.

**Steps**
1. New Project > Java Application > name `Assignment6`.
2. Paste the code and run.

```java
package assignment6;

import javax.swing.*;
import java.awt.*;
import java.util.Random;

public class Assignment6 extends JFrame
{
    private final JLabel display = new JLabel("Hello World", SwingConstants.CENTER);
    private final JComboBox<String> fontBox;
    private final JSpinner sizeSpinner = new JSpinner(new SpinnerNumberModel(24, 8, 100, 2));
    private final JCheckBox boldBox   = new JCheckBox("Bold");
    private final JCheckBox italicBox = new JCheckBox("Italic");
    private final JTextField textField = new JTextField("Hello World", 12);
    private final Random rd = new Random();

    public Assignment6()
    {
        setTitle("Colors and Fonts");
        setSize(850, 420);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        // All fonts installed on the system
        String[] fonts = GraphicsEnvironment.getLocalGraphicsEnvironment()
                                            .getAvailableFontFamilyNames();
        fontBox = new JComboBox<>(fonts);
        fontBox.setSelectedItem("Serif");

        JButton btnColor  = new JButton("Choose Color");
        JButton btnRandom = new JButton("Random Color");
        JButton btnApply  = new JButton("Apply");
        JButton btnAll    = new JButton("Show Many Fonts");

        JPanel controls = new JPanel(new FlowLayout(FlowLayout.CENTER, 8, 8));
        controls.add(new JLabel("Text:"));  controls.add(textField);
        controls.add(new JLabel("Font:"));  controls.add(fontBox);
        controls.add(new JLabel("Size:"));  controls.add(sizeSpinner);
        controls.add(boldBox);
        controls.add(italicBox);
        controls.add(btnColor);
        controls.add(btnRandom);
        controls.add(btnApply);
        controls.add(btnAll);

        add(controls, BorderLayout.NORTH);
        add(display,  BorderLayout.CENTER);

        updateFont();

        // ----- Events -----
        btnApply.addActionListener(e -> {
            display.setText(textField.getText());
            updateFont();
        });

        fontBox.addActionListener(e -> updateFont());
        sizeSpinner.addChangeListener(e -> updateFont());
        boldBox.addActionListener(e -> updateFont());
        italicBox.addActionListener(e -> updateFont());

        btnColor.addActionListener(e -> {
            Color c = JColorChooser.showDialog(this, "Select a color", display.getForeground());
            if (c != null) display.setForeground(c);
        });

        btnRandom.addActionListener(e ->
            display.setForeground(new Color(rd.nextInt(255), rd.nextInt(255), rd.nextInt(255))));

        // Equivalent of the PDF program: print "Hello World" in many fonts/colors
        btnAll.addActionListener(e -> showManyFonts(fonts));
    }

    private void updateFont()
    {
        int style = Font.PLAIN;
        if (boldBox.isSelected())   style |= Font.BOLD;
        if (italicBox.isSelected()) style |= Font.ITALIC;
        int size = (Integer) sizeSpinner.getValue();
        display.setFont(new Font((String) fontBox.getSelectedItem(), style, size));
    }

    private void showManyFonts(String[] fonts)
    {
        JFrame f = new JFrame("All Fonts");
        f.setSize(600, 600);
        f.setLocationRelativeTo(this);

        JPanel p = new JPanel()
        {
            @Override
            protected void paintComponent(Graphics g)
            {
                super.paintComponent(g);
                int y = 30, sz = 14;
                for (int i = 0; i < Math.min(fonts.length, 20); i++)
                {
                    g.setFont(new Font(fonts[i], Font.BOLD, sz));
                    g.setColor(new Color(rd.nextInt(200), rd.nextInt(200), rd.nextInt(200)));
                    g.drawString("Hello World  (" + fonts[i] + ")", 20, y);
                    y += sz + 12;
                    sz++;
                }
            }
        };
        f.add(new JScrollPane(p));
        f.setVisible(true);
    }

    public static void main(String[] args)
    {
        SwingUtilities.invokeLater(() -> new Assignment6().setVisible(true));
    }
}
```

## Method B: NetBeans GUI builder (as in your lab PDF)

1. Right-click package > **New > JFrame Form** > `NewJFrame`.
2. Drag a **JPanel** onto the frame, stretch it large.
3. Drag one **JButton** onto the panel > **Edit Text** > `Click`.
4. Right-click the button > **Events > Action > actionPerformed**.
5. Add imports at the top:
```java
import java.awt.*;
import java.util.*;
```
6. Paste this inside the generated method:

```java
private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {
    GraphicsEnvironment ge = GraphicsEnvironment.getLocalGraphicsEnvironment();
    String s[] = ge.getAvailableFontFamilyNames();
    Graphics g1 = jPanel1.getGraphics();
    Random rd = new Random();

    int y = 50;
    int sz = 20;
    for (int i = 0; i < s.length; i++) {
        Font f = new Font(s[i], Font.BOLD, sz);   // use Font.ITALIC for italic
        g1.setFont(f);

        int r = rd.nextInt(255);
        int g = rd.nextInt(255);
        int b = rd.nextInt(255);
        g1.setColor(new Color(r, g, b));

        g1.drawString("Hello World", 50, y);
        y = y + 20;
        sz = sz + 1;
    }
}
```

7. Run with **Shift + F6**.

---

# Quick reference for the remaining lab assignments (7 to 14)

Not part of these 5 papers, but in the same lab file. Their full code is in your PDF.

| # | Topic | NetBeans approach |
|---|---|---|
| 7 | Swing components | New JFrame Form: JLabel, JTextField, JTextArea, JCheckBox, JRadioButton + ButtonGroup, JComboBox, JList, JButton |
| 8 | Dialog boxes and menus | JFrame Form: JMenuBar, JPopupMenu, `JOptionPane`, `JFileChooser`, `JColorChooser` |
| 9 | Event handling | JFrame Form: mouse events (`mouseEntered`, `mouseClicked`) and key events (`keyTyped`) |
| 10 | Multithreading | Java Application: class extends `Thread`, call `start()` |
| 11 | Exception handling | Java Application: try / catch / finally |
| 12 | File class | Java Application: put `sorcefile.txt` in the project root folder |
| 13 | JDBC | JFrame Form + database. Note `sun.jdbc.odbc.JdbcOdbcDriver` was removed in Java 8; use another JDBC driver (e.g. SQLite or MySQL) |
| 14 | Packages | Create `mypackage` (Right-click Source Packages > New > Java Package), add `NewClass`, then `import mypackage.NewClass;` |

---

# Exam-day tips

1. **Create the project first**, then type or paste code. Keep the class name equal to the file name.
2. **Match the package line** to the package NetBeans created (or delete it).
3. **Console input:** click inside the Output window before typing.
4. **Errors:** the red bulb icon in the left margin (Alt + Enter) gives quick fixes such as adding missing imports.
5. **Auto-fix imports:** Ctrl + Shift + I.
6. **Format code:** Alt + Shift + F.
7. **Take screenshots** of the output for your journal and write the aim, algorithm, code and output for each program.
