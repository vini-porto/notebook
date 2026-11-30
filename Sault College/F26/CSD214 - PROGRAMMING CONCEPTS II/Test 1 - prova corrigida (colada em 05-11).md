---
tags: [csd214, test1]
---

# CSD214 Test 1 — prova corrigida (colada no chat em 05/11/2026)

Nota: 67.83/100. Análise dos erros em [[Erros - CSD214]].




Vinicius Porto Silva
Test 1 - Results
Attempt 1 of 1
Written Nov 3, 2026 10:34 AM - Nov 3, 2026 12:20 PM
Released Nov 5, 2026 12:01 AM
26f-midterm
Question 1        
This code prints [Intro, Bridge]. Why doesn't "Outro" appear in the output?

static void rebuild(List<String> songs) {
    songs.add("Bridge");
    songs = new ArrayList<>();
    songs.add("Outro");
}

List<String> playlist = new ArrayList<>(List.of("Intro"));
rebuild(playlist);
System.out.println(playlist);
Selected
rebuild() received a copy of the reference; reassigning songs changed only that local copy, so "Outro" went into a list the caller never sees

Unselected
Once a method reassigns a parameter, the compiler ignores any later calls made through that parameter

Unselected
A list built from List.of(...) is immutable, so only the first add() was allowed to change it

Unselected
Java passes objects by reference, but the new ArrayList is garbage-collected as soon as it is created, so its add() has no effect


Hide question 1 feedback
Feedback
Java always passes a copy of the reference. songs.add("Bridge") mutates the caller's list through that copy; reassigning songs only redirects the method's local copy to a new list. new ArrayList<>(List.of(...)) is mutable, and nothing about reassignment makes the compiler skip calls.

Question 2        
This code prints S:circle. Which explanation is correct?

class Shape  { String name() { return "shape"; } }
class Circle extends Shape {
    @Override String name() { return "circle"; }
}
class Renderer {
    static String draw(Shape s)  { return "S:" + s.name(); }
    static String draw(Circle c) { return "C:" + c.name(); }
}

Shape s = new Circle();
System.out.println(Renderer.draw(s));
Selected
The overload is chosen at compile time from the declared type Shape; the override of name() is chosen at runtime from the actual object, a Circle

Unselected
The declared type Shape decides both choices, but Circle's constructor replaces Shape's name() method on the object

Unselected
Static methods can't be overloaded for subclasses, so draw(Circle) is ignored; Circle's name() runs because Circle was compiled last

Unselected
Both choices are made at runtime from the actual object, but draw(Shape) wins because it is declared first


Hide question 2 feedback
Feedback
Overloading and overriding are resolved at different times. Which draw() runs is fixed at compile time from the declared type of the argument (Shape). Which name() runs is decided at runtime by dynamic dispatch on the object's actual type (Circle). Declaration order and compile order play no part.

Question 3        
In a gym app, two Member objects must count as equal whenever they have the same membership ID, and a member's points balance changes on every visit. A developer converts the class to record Member(String id, String name, int points). Why does that break the equality rule?

Unselected
Records can't have an equals() method at all, so == is used instead

Selected
A record's generated equals() compares every component, so two objects with the same ID but different points are unequal

Unselected
Records compare only their first component, which happens to be the ID, so equality is unchanged and nothing breaks

Unselected
Record components can't be Strings, so the ID would have to become an int


Hide question 3 feedback
Feedback
A record's equals()/hashCode() are content-based: every component counts. Its components are also final, so the points balance couldn't change in place anyway. A record suits a fixed set of values; identity and mutable state call for a class.

Question 4        
Why does TemperatureSensor fail to compile?

public class Sensor {
    private final String location;
    public Sensor(String location) { this.location = location; }
}

public class TemperatureSensor extends Sensor {
    private final double maxCelsius;
    public TemperatureSensor(String location, double maxCelsius) {
        this.maxCelsius = maxCelsius;
    }
}
Unselected
location is private, so TemperatureSensor is not allowed to initialize it

Incorrect ResponseSelected
Constructors are inherited, so TemperatureSensor must not declare its own constructor

Unselected
It compiles; location is simply left null

Correct AnswerUnselected
Java inserts an implicit super() call, and Sensor has no no-argument constructor


Hide question 4 feedback
Feedback
A constructor that doesn't call super(...) or this(...) gets an implicit super(). Sensor only has Sensor(String), so the implicit call cannot resolve. The fix is super(location) as the first statement.

Question 5        
Dog overrides Animal's speak() method. After Animal a = new Dog();, calling a.speak() runs Dog's version. Why?

Incorrect ResponseSelected
The declared type (Animal) decides which override runs, and Dog's speak() replaced Animal's for every object

Correct AnswerUnselected
The actual type of the object decides which override runs, whatever the variable's declared type

Unselected
Java always runs the most recently written version of a method

Unselected
new Dog() turns the Animal variable (a) into a Dog variable


Hide question 5 feedback
Feedback
The declared type decides which methods you may call; the runtime type of the object decides which override runs. That runtime selection (dynamic dispatch) is what makes polymorphism work.

Question 6        
A Workshop class has the invariant "the number of registered attendees never exceeds the capacity". Attendees are kept in a private ArrayList<Attendee>, and register() refuses an attendee when the workshop is full. Which additions would let client code break the invariant? Select all that apply.

Unselected
Declaring the class final

Correct AnswerIncorrect ResponseUnselected
A getAttendees() method that returns the private ArrayList itself

Incorrect ResponseSelected
A getCapacity() method that returns the capacity as an int

Correct AnswerSelected
A public setCapacity(int) method that assigns the capacity field directly

Incorrect ResponseSelected
A private isFull() helper called from register()


Hide question 6 feedback
Feedback
setCapacity could set the capacity below the current number of attendees without any check. Returning the internal list lets a client add attendees directly, skipping register(). Returning a primitive copies the value, private helpers are not part of the public interface, and final only prevents subclassing.

Question 7        
Requirement: "A community theatre wants to sell season passes. Patrons pay at the box office using the theatre's card reader. Every season pass has a holder name and a start date. A 'subscription' is what the box office staff call a season pass. When a pass is sold, the day's sales total must be updated." Match each phrase to how it should be treated in the model.

__4__        
A synonym to resolve, not a separate class

Incorrect Response    __1__    (3)    
Context outside the model's scope

__5__        
A behaviour (method) of some class

__2__        
An attribute (field) of a class

Incorrect Response    __3__    (1)    
A class in the model

1.    
season pass

2.    
start date

3.    
the theatre's card reader

4.    
subscription

5.    
update the day's sales total


Hide question 7 feedback
Feedback
The season pass is a thing the system manages; its start date is information it remembers; the card reader is how people reach the system, not part of the model; 'subscription' names the same concept; updating a total is something an object does.

Question 8        
In a game-rental shop, Checkout.process(Rentable item) works with any Rentable. A colleague proposes that Checkout should also update availability itself: if (item instanceof BoardGame g) g.setCopiesAvailable(g.getCopiesAvailable() - 1); and similar branches for other types. What is the strongest objection?

Unselected
Checkout would then need to keep a list of everything it has rented out

Selected
Checkout would need to know every concrete rentable type, so each new type means editing Checkout

Unselected
It breaks encapsulation, because copiesAvailable is a private field of BoardGame

Unselected
instanceof is too slow to call on every rental


Hide question 8 feedback
Feedback
The item knows how being rented affects it, so that responsibility belongs to the item (behind the Rentable contract). Moving it into Checkout couples Checkout to concrete types and gives up the abstraction that lets new types work unchanged. Encapsulation isn't the issue, since a setter is used, and performance is irrelevant.

Question 9        
During a CRC walkthrough, an object receives a request that it cannot satisfy and that no collaborator can help with. The right conclusion is that the request is outside the system's scope and can be dropped.

Incorrect Response
Selected    True
Correct Answer
Unselected    False

Hide question 9 feedback
Feedback
An unanswerable request usually means the model is missing a responsibility or a class. Finding that before implementation is the point of a walkthrough. Scope is decided from the requirements, not from gaps in the model.

Question 10        
When analysing requirements, every noun in the text should become a class in the design.

Unselected    True
Selected    False

Hide question 10 feedback
Feedback
Nouns are only candidates. Some become attributes of another class, some are synonyms for a concept already in the model, and some describe the environment and are out of scope.

Question 11        
A hardware store models Tool (abstract) with subclasses Drill and Saw, and Finish (abstract) with Paint and Stain. A new requirement says some drills and some paints can be rented by the day. Which model fits best?

Correct AnswerUnselected
An interface Rentable, implemented only by the classes that can be rented

Unselected
A new concrete class Rental, sold as a separate item

Incorrect ResponseSelected
Add getDailyRate() to the common base class so every product has it, returning zero where renting doesn't apply

Unselected
An abstract class RentableProduct inserted above both Tool and Finish


Hide question 11 feedback
Feedback
Renting is a capability that cuts across two unrelated branches. A class can extend only one class, and an inserted abstract class would force the capability onto everything below it. An interface lets exactly the right types opt in. Putting the method on every product forces it onto types it doesn't apply to.

Question 12        
Checkout.process(Rentable item) already works for board games and game consoles. The shop now adds class Kayak implements Rentable. What has to change in Checkout so kayaks can be rented?

Selected
Nothing; Checkout already works with anything that implements Rentable

Unselected
Add a process(Kayak kayak) method to Checkout

Unselected
Add an instanceof Kayak branch inside process()

Unselected
Make Checkout extend Kayak


Hide question 12 feedback
Feedback
Checkout depends on the Rentable abstraction, not on concrete classes. Any new implementer works with it unchanged, and dynamic dispatch calls Kayak's own methods.

Question 13        
Once the CRC walkthroughs are finished and the class diagram is drawn, the model should be treated as final; needing to change it during implementation shows the analysis was done incorrectly.

Incorrect Response
Selected    True
Correct Answer
Unselected    False

Hide question 13 feedback
Feedback
Analysis and design are iterative: the first model is a hypothesis that scenarios, prototypes and tests keep refining. The goal is a model that satisfies the requirements and can evolve, not the 'one correct' design.

Question 14        
A gym app has an abstract Service that implements Bookable, whose contract includes getPrice(). GroupClass and PersonalTraining both extend Service. Because the requirements said "group classes have a title, a room and a price", an analyst put price in GroupClass. Another analyst later added price to PersonalTraining. What does this reveal?

Incorrect ResponseSelected
Price should be removed from the services and stored by whatever class takes the bookings

Correct AnswerUnselected
Every Bookable service needs a price, so the field should be generalized up into Service

Unselected
The duplication is harmless, because each class can validate its price differently

Unselected
PersonalTraining should extend GroupClass so it can inherit price


Hide question 14 feedback
Feedback
The wording of one requirement placed the field too low in the hierarchy. Everything Bookable must answer getPrice(), so the field belongs in the common parent; then any later change to it (its type or its validation) happens in one place. Personal training is not a kind of group class.

Question 15        
Checkout.process takes a Rentable (an interface), not a RentalItem (the abstract base class most rentable items extend). Which of these are consequences of that choice? Select all that apply.

Incorrect ResponseSelected
Checkout must be modified whenever a new RentalItem subclass is added

Incorrect ResponseSelected
The JVM has to run instanceof checks to find the right rentOut() at runtime

Correct AnswerSelected
A class that implements Rentable but doesn't extend RentalItem can still be processed

Correct AnswerIncorrect ResponseUnselected
Checkout can only call what Rentable declares, unless it casts

Correct AnswerIncorrect ResponseUnselected
Checkout can be unit tested with a tiny fake Rentable written in the test


Hide question 15 feedback
Feedback
Depending on the narrow abstraction means anything that satisfies the contract works, including test doubles, but Checkout can only use what the contract offers. New subclasses need no change, and dynamic dispatch picks the override without any instanceof checks.

Question 16        
Every appointment is for exactly one patient, so an analyst writes class Appointment extends Patient to give each appointment access to the patient's name and phone number. What is the main problem?

Unselected
Appointment should be the superclass and Patient the subclass

Unselected
Nothing; inheritance is the usual way to share fields between related classes

Selected
An appointment is not a kind of patient; this is an association (an Appointment has a Patient), not inheritance

Unselected
Inheritance is fine here, but Patient must be made abstract


Hide question 16 feedback
Feedback
Inheritance means 'is a kind of'. Using it just to reach another object's data creates a false is-a relationship: every appointment would be a patient, with its own copy of patient data. The relationship is an association: an Appointment holds a reference to its Patient.

Question 17        
Document.validate() checks the fields every document has (title, owner). Invoice extends Document overrides validate() to check its own fields (amount, due date) but does not call super.validate(). The code compiles, but the title and owner checks never run for invoices. Why?

Unselected
validate() would have to be declared abstract in Document for its checks to be inherited

Unselected
Document's fields are private, so Invoice objects don't have a title or owner to check

Selected
An overriding method replaces the parent's version entirely; only constructors call their parent automatically

Unselected
Java does call super.validate() automatically, but only after Invoice's version returns, and by then validation has finished


Hide question 17 feedback
Feedback
Only constructors get an automatic super() call. An overriding method replaces the parent's version, so the inherited checks run only if the override calls super.validate() itself.

Question 18        
In a rental app, Checkout depends on the Rentable interface, and the domain class Movie has a method loadFrom(Scanner keyboard) that prompts the user for its fields. Why is Movie's dependency a design problem when Checkout's is not?

Unselected
Scanner is a concrete class, while every dependency on an interface is automatically harmless

Selected
Movie is tied to one input technology, so a UI change forces a domain class to change; Rentable is a stable domain abstraction

Unselected
Movie has more methods than Checkout, so it should have fewer dependencies

Unselected
Scanner is a JDK class, and domain classes must never depend on JDK classes


Hide question 18 feedback
Feedback
The question is what a change ripples into. Reading a keyboard is not one of a movie's responsibilities, so the console concern leaks into the domain. Checkout depends only on what it needs from the domain. Domain classes use JDK types like String and BigDecimal all the time, and depending on an interface doesn't help if the interface itself drags in the wrong concern.

Question 19        
Which of these classes has more than one reason to change?

Unselected
PdfWriter, which writes any document to a PDF file

Unselected
TaxRate, which holds a rate and applies it to an amount

Selected
PayrollRun, which calculates pay, formats pay stubs as PDFs, and saves them to the database

Unselected
Address, which stores a street, city and postal code


Hide question 19 feedback
Feedback
PayrollRun changes when pay rules change, when the stub layout changes, and when the storage changes: three unrelated reasons. Each of the others has one coherent job.

Question 20        
Match each code fragment to the UML relationship it best represents.

Incorrect Response    __3__    (1)    
Association

__4__        
Realization

__5__        
Generalization (inheritance)

__2__        
Dependency

Incorrect Response    __1__    (3)    
Composition

1.    
class Course { private Instructor instructor; } (instructors exist on their own)

2.    
class Printer { void print(Document doc) { ... } } (doc is not stored)

3.    
class Invoice { private final List<InvoiceLine> lines; } (lines are created inside Invoice and never shared)

4.    
class Circle implements Drawable

5.    
class SavingsAccount extends Account


Hide question 20 feedback
Feedback
A stored reference is an association; a parameter used only during a call is a dependency; parts created and owned by the whole, with no life of their own, are composition; implementing an interface is realization; extending a class is generalization.

Question 21        
A class diagram shows an association from Owner (multiplicity 1) to Building (multiplicity 0..*), and a composition from Building (multiplicity 1) to Room (multiplicity 1..*). Which statement is consistent with the diagram?

Unselected
One room may belong to two different buildings

Unselected
A building with no rooms is valid

Unselected
Deleting an owner must delete all of their buildings

Selected
An owner who owns no buildings is valid


Hide question 21 feedback
Feedback
0..* allows zero buildings. 1..* requires at least one room; composition gives each room exactly one owning building; and the Owner–Building link is a plain association, which implies nothing about lifetime.

Question 22        
Match each design question to the UML diagram that best answers it.

__3__        
Object diagram

__4__        
State machine diagram

__1__        
Package diagram

__2__        
Sequence diagram

__5__        
Class diagram

1.    
Does anything in the persistence package depend on the user-interface package?

2.    
When a user checks out, in what order do the UI, the order service and the payment gateway call each other?

3.    
Right after the sample data loads, which Member objects exist and which Locker does each refer to?

4.    
An order goes from placed to shipped to delivered or returned. Which changes are allowed?

5.    
Which classes implement Shippable, and which extend Parcel?


Hide question 22 feedback
Feedback
Package: module-level dependencies. Sequence: messages over time. Object: a runtime snapshot of instances. State machine: one object's states and transitions. Class: static types and their relationships.

Question 23        
A film archive's most common operation is looking up a film by its catalogue code. The catalogue screen lists films in the order they were added, and re-adding a film with an existing code must replace it without moving it in that list. Which declaration fits best?

Unselected
Map<String, Film> films = new TreeMap<>();

Unselected
List<Film> films = new ArrayList<>();

Incorrect ResponseSelected
Map<String, Film> films = new HashMap<>();

Correct AnswerUnselected
Map<String, Film> films = new LinkedHashMap<>();


Hide question 23 feedback
Feedback
A map keyed by catalogue code makes lookup direct and keys unique. LinkedHashMap keeps insertion order, and put() on an existing key replaces the value in place. HashMap promises no order, TreeMap sorts by key (not insertion order), and a list needs a linear search to find or replace by code.

Question 24        
A blog post has tags. Each tag may appear only once on a post, and the order of the tags doesn't matter. Which collection type expresses that best?

Unselected
List<String>

Selected
Set<String>

Unselected
String[]

Unselected
Map<String, String>


Hide question 24 feedback
Feedback
'Each value at most once' is exactly what a Set promises. A List or an array allows duplicates and keeps an order that doesn't matter here, and a Map is for looking up values by key.

Question 25        
Patron.equals() and hashCode() are both computed from the patron's name and email. This code prints false 1. Why does the set still have a size of 1 when contains() returns false?

Set<Patron> patrons = new HashSet<>();
Patron p = new Patron("Lin", "lin@example.com");
patrons.add(p);
p.setEmail("lin.w@example.com");
System.out.println(patrons.contains(p) + " " + patrons.size());
Unselected
HashSet stores a copy of each object, and the stored copy still has the old email, so it isn't equal to p

Unselected
contains() compares with ==, and changing a field gives the object a new identity

Selected
The object is still in the set, but it was filed under the hash code from its old email; contains() looks under the new hash code and doesn't find it

Unselected
setEmail() created a new Patron object, and the set still holds the old one


Hide question 25 feedback
Feedback
A hash-based set files each object by its hash code when it is added. Changing a field used by hashCode() leaves the object in the old bucket, so lookups by the new hash miss it. Fields used in hashCode() must not change while the object is in the set, which is one reason to base equality on an identifier that never changes.

Question 26        
ReadOnlyFile extends File, and overrides write() to throw UnsupportedOperationException. Code throughout the app accepts a File and writes to it. Which diagnosis and fix are best?

Unselected
Nothing is wrong; throwing an exception is the standard way to disable an inherited method

Incorrect ResponseSelected
OCP is violated; check for ReadOnlyFile with instanceof before every write

Unselected
SRP is violated; move write() into a separate FileWriter class and keep the exception

Correct AnswerUnselected
LSP is violated; separate the capabilities so read-only files are not a kind of writable file


Hide question 26 feedback
Feedback
Code written against File can no longer safely accept every subtype, so the subtype breaks the promise of its base type. The fix is to model the capabilities correctly (for example, a readable type and a writable type). Type checks in callers just push the problem outward.

Question 27        
Match each situation to the SOLID principle that best describes the problem.

__2__        
Single Responsibility

__1__        
Open/Closed

__4__        
Interface Segregation

__5__        
Liskov Substitution

__3__        
Dependency Inversion

1.    
Adding a new payment type means editing the same if/else chain in PaymentProcessor again

2.    
Invoice calculates its totals, formats itself as HTML and emails itself

3.    
ReportService creates a new MySqlReportStore() in its constructor

4.    
A Machine interface declares print(), scan() and fax(), so a basic printer implements fax() as an empty method

5.    
Square extends Rectangle, and setWidth() also changes the height, breaking code that sets them separately


Hide question 27 feedback
Feedback
OCP: each new variation forces edits to central code. SRP: unrelated reasons to change in one class. DIP: high-level code builds a low-level detail itself. ISP: an interface forces irrelevant operations on implementers. LSP: a subtype breaks the expectations of its base type.

Question 28        
Because the Dependency Inversion Principle says to depend on abstractions, every class in an application should be given its own interface (for example, an InvoiceInterface for Invoice).

Unselected    True
Selected    False

Hide question 28 feedback
Feedback
SOLID principles are heuristics, not a scorecard. An interface earns its place when a real variation, boundary or test seam needs it. An interface for every class adds layers with no benefit.

Question 29        
This switch has no default and no case Triangle, yet it compiles, and describe(new Triangle()) returns "polygon". Why?

sealed interface Shape permits Circle, Polygon {}
record Circle(double radius) implements Shape {}
sealed class Polygon implements Shape permits Triangle {}
final class Triangle extends Polygon {}

static String describe(Shape s) {
    return switch (s) {
        case Polygon p -> "polygon";
        case Circle c  -> "circle";
    };
}
Incorrect ResponseSelected
Switches over sealed types don't need to be exhaustive; a missing case would throw at runtime instead

Unselected
The compiler adds a hidden default branch to switches over sealed types

Correct AnswerUnselected
Every Triangle is a Polygon, so case Polygon covers it; sealing guarantees each type matches some case, not necessarily its own case

Unselected
Final classes such as Triangle are not allowed to appear in a switch


Hide question 29 feedback
Feedback
The compiler accepts the switch because the sealed hierarchy lets it prove every possible Shape matches a case. It cannot know you wanted triangles handled differently, so if a Triangle case is forgotten, triangles silently get polygon handling. Only a test for triangles would catch that.

Question 30        
You want a repeatable unit test that checks what ReceiptPrinter prints, without changing global state. Which change is best?

public class ReceiptPrinter {
    public void print(List<LineItem> items) {
        LocalDate today = LocalDate.now();
        System.out.println("Receipt " + today);
        for (LineItem item : items) System.out.println(item);
    }
}
Selected
Pass the PrintStream and a Clock (or the date) in through the constructor, so a test can supply its own

Unselected
Add a boolean testMode field that skips printing during tests

Unselected
Call System.setOut() in the test and compare the output with today's date

Unselected
Make print() static so the test doesn't need an object


Hide question 30 feedback
Feedback
Both hidden dependencies (the console and the current date) are created or looked up inside the method. Injecting them gives the test control over each, with no global state. Swapping System.out works but is global, and the date would still change from day to day. A test-mode flag means the test no longer exercises the real code.

Question 31        
Which features of this class make it hard to unit test? Select all that apply.

public class SalesReport {
    private final Connection conn = DriverManager.getConnection(DB_URL);
    private static int reportsRun = 0;

    public void run(Scanner input) {
        reportsRun++;
        String month = input.nextLine();
        // ... queries conn, then prints totals with System.out.println ...
    }
}
Correct AnswerSelected
It increments a static counter shared by every instance

Correct AnswerSelected
It opens its own database connection when it is constructed

Unselected
It takes its Scanner as a parameter

Unselected
It is a public class

Correct AnswerIncorrect ResponseUnselected
It writes its results straight to System.out


Hide question 31 feedback
Feedback
Creating its own connection means every test needs a real database. Static mutable state leaks between tests. Printing directly makes results hard to check. Taking the Scanner as a parameter is the good part: that's dependency injection.

Question 32        
If the unit tests for every class pass, the application as a whole must work correctly.

Unselected    True
Selected    False

Hide question 32 feedback
Feedback
Each class can behave correctly on its own and the classes can still fail to work together. Integration and end-to-end tests answer different questions from unit tests.

Question 33        
Before refactoring an old loyalty-points module, you wrote a test recording that redeeming more points than a member has leaves a negative balance, with a comment saying it records current behaviour. Later you deliberately change the code to refuse such redemptions, and that test fails. What should you do?

Selected
Update the test to expect the new behaviour, with a comment explaining the deliberate change

Unselected
Delete the test, since it was recording a bug

Unselected
Revert the change, because the tests define correct behaviour

Unselected
Disable the test with @Disabled until someone reviews it


Hide question 33 feedback
Feedback
The test did its job: it detected a change in behaviour. Because the change is intended, the test changes on purpose too, and it then guards the new rule. Deleting or disabling it would remove the protection.

Question 34        
A team has 300 end-to-end tests and 20 unit tests. The suite takes 40 minutes, and when a test fails it often takes an hour to find which class is at fault. What is the best advice?

Unselected
Delete the end-to-end tests, since unit tests already cover everything

Selected
Move most checks down to fast, focused unit tests, and keep a few end-to-end tests for critical workflows

Unselected
Add more end-to-end tests so that failures are caught earlier

Unselected
Run the suite only before releases, to save time


Hide question 34 feedback
Feedback
Each level answers a different question. Unit tests are fast and point at the failing behaviour; a smaller number of E2E tests still checks that the critical workflows hang together. Running the suite less often wastes its regression value.

Question 35        
A test passes when it runs on its own but fails when the whole suite runs, because an earlier test leaves data behind in a shared static list. Which property of a good test is missing?

Selected
Independence: it shouldn't depend on which tests ran before it

Unselected
Readability: its name should describe the behaviour

Unselected
Coverage: it should execute every line of the class

Unselected
Speed: it should run quickly enough to run often


Hide question 35 feedback
Feedback
Good tests start from the same known state every time, so they pass or fail regardless of order. Shared static state is a common cause of order-dependent tests.

Question 36        
Match each activity to the testing strategy it describes.

__2__        
Smoke testing

__4__        
Characterization testing

__5__        
End-to-end testing

__3__        
Fuzz testing

__1__        
Regression testing

1.    
After every merge, rerun the whole suite to make sure a new report type didn't break the existing ones

2.    
Before the 20-minute suite runs, check that the app starts and the main menu appears

3.    
Feed the quantity prompt "", "abc", "-0", "1e309" and a 10,000-character string, looking for crashes

4.    
Before refactoring old code, record what calculateFee() returns now, even where it is wrong

5.    
Script a whole session: register a member, book a class, log out, then check the booking was saved


Hide question 36 feedback
Feedback
Regression: guard behaviour that used to work. Smoke: broad, shallow health check. Fuzz: unexpected or malformed input. Characterization: pin down current behaviour before changing code. End-to-end: a complete workflow through the normal entry point.

Question 37        
Two test classes each call System.setIn(...) with their own scripted input, and the build runs test classes in parallel. What is the main risk?

Unselected
The JVM refuses to replace System.in while another test is running

Unselected
System.setIn() only works in the first test that calls it

Unselected
There is no risk, because each test class runs in its own JVM

Selected
One test can end up reading the other's input, so tests fail intermittently depending on timing


Hide question 37 feedback
Feedback
System.in is global state shared by all code in the JVM. Injecting a Scanner (or other input source) gives each test its own input with nothing shared, which makes injection a cleaner testing seam than replacing global state.

Question 38        
An end-to-end test runs a scripted session (add an item priced 150.00 to the cart, check out, quit) and only asserts that app.run() returns without throwing. Which bug would this test miss?

Correct AnswerUnselected
Checking out charges 15.00 instead of 150.00

Unselected
The app doesn't compile after a change to the cart

Incorrect ResponseSelected
An unhandled NumberFormatException when parsing the price

Unselected
The checkout menu throws a NullPointerException


Hide question 38 feedback
Feedback
'Didn't crash' only catches crashes. A wrong total is a silent, observable failure, so a good end-to-end assertion checks the result of the workflow, not just that it finished.

