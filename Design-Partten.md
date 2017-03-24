# Mainly used patterns are:

## **Facade-pattern**
_The Facade design pattern is often used when a system is very complex or difficult to understand because the system has a large number of interdependent classes or its source code is unavailable. This pattern hides the complexities of the larger system and provides a simpler interface to the client. It typically involves a single wrapper class that contains a set of members required by client. These members access the system on behalf of the facade client and hide the implementation details._

**Step 1**

Create an interface.

_**Shape.java**_

````````````public interface Shape {````````````
  ````````````void draw();````````````
````````````}````````````


**Step 2**

Create concrete classes implementing the same interface.

_**Rectangle.java**_

`public class Rectangle implements Shape {`
 
   `@Override`
   `public void draw() {`
      `System.out.println("Rectangle::draw()");`
   `}`
`}`


_**Square.java**_

`public class Square implements Shape {`
 
   `@Override`
   `public void draw() {`
      `System.out.println("Square::draw()");`
   `}`
`}`


_**Circle.java**_

`public class Circle implements Shape {`
 
   `@Override`
   `public void draw() {`
      `System.out.println("Circle::draw()");`
   `}`
`}`


**Step 3**

Create a facade class.

_**ShapeMaker.java**_

`public class ShapeMaker {`
   `private Shape circle;`
   `private Shape rectangle;`
   `private Shape square;`
 
   `public ShapeMaker() {`
      `circle = new Circle();`
      `rectangle = new Rectangle();`
      `square = new Square();`
   `}`
 
   `public void drawCircle(){`
      `circle.draw();`
   `}`
   `public void drawRectangle(){`
      `rectangle.draw();`
   `}`
   `public void drawSquare(){`
      `square.draw();`
   `}`
`}`


**Step 4**

Use the facade to draw various types of shapes.

_**FacadePatternDemo.java**_

`public class FacadePatternDemo {`
   `public static void main(String[] args) {`
      `ShapeMaker shapeMaker = new ShapeMaker();`
 
      `shapeMaker.drawCircle();`
      `shapeMaker.drawRectangle();`
      `shapeMaker.drawSquare();        `
   `}`
`}`


**Step 5**

Verify the output.

Circle::draw()
Rectangle::draw()
Square::draw()