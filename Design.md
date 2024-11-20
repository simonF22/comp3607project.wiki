# Design Patterns Used:

## 1. Strategy Pattern

Why We Use Strategy in Our Project:

The Strategy pattern allows the program to use different approaches to handling chatbot-related tasks, such as generating chatbot scripts or evaluating chatbots on a platform. Each strategy focuses on one specific task.

Where We Used It:

**ChatBotStrategy:** Interface for chatbot operations.

`public interface EvaluationStrategy {`

`   void evaluate(Class<?> clazz, Map<String, Integer> tests, Map<String, String> feedback);`

`   Map<String, String> getFeedback(); `

`   Map<String, Integer> getTests();`

`}`

Implementations:

* **ChatBotGeneratorStrategy:** Handles the creation of chatbot scripts.

>     public ChatBotGeneratorStrategy(Map<String, Integer> tests, Map<String, String> feedback) {
>         this.tests = tests;
>         this.feedback = feedback;
>     }
> 

* **ChatBotPlatformStrategy:** Evaluates chatbot performance on specific platforms.

>     public ChatBotPlatformStrategy(Map<String, Integer> tests, Map<String, String> feedback) {
>         this.tests = tests;
>         this.feedback = feedback;
>    }

### Benefits: 

* Flexibility: Different chatbot tasks (like generating scripts or evaluating performance) are handled by their own strategies (ChatBotGeneratorStrategy and ChatBotPlatformStrategy). This makes it easy to switch between tasks or add new ones (e.g., a ChatBotSimulationStrategy) without changing the existing code.

* Code Reuse: Shared logic, like input handling or validation, can be reused in multiple strategies while task-specific logic is kept separate.

## 2. Observer Pattern

Why We Use It: The Observer pattern allows us to send updates about chatbot tasks to different parts of the program. For example, we log the progress of chatbot evaluations to the console.

Where We Use It:

### EvaluationObserver: Defines the update behavior.

` public interface EvaluationObserver {`

`     void onEvaluationStart(String className);`

`     void onEvaluationComplete(String className);`
` }`

### ConsoleLoggerObserver: Logs messages during the evaluation process.

`public class ConsoleLoggerObserver implements EvaluationObserver {`

    `@Override`
    `public void onEvaluationStart(String className) {`

        `System.out.println("Starting evaluation of Class: " + className + "...");`

    `}`

    @Override
    public void onEvaluationComplete(String className) {
        System.out.println("...Completed evaluation of Class: " + className);
    }
}

``
### Benefits:

* Real-Time Feedback: Observers like ConsoleLoggerObserver provide immediate updates about the progress of chatbot evaluations. This is especially useful for debugging and monitoring long-running tasks.

* Loosely Coupled Notifications: The evaluation logic doesn’t need to know the details of how notifications are handled. It simply sends updates, and the observers (like the logger) decide how to handle them.

## 3. Template Pattern

Template Interface: The EvaluationStrategy interface defines the template for evaluation, ensuring all subclasses conform to the same method signatures.

`public interface EvaluationStrategy {

    void evaluate(Class<?> clazz, Map<String, Integer> tests, Map<String, String> feedback);

    Map<String, String> getFeedback(); 

    Map<String, Integer> getTests();
}`

Implementations: Each concrete strategy customizes the evaluate method, which acts as the variable part of the template.

`public class ChatBotGeneratorStrategy implements EvaluationStrategy {
    private Map<String, Integer> tests;
    private Map<String, String> feedback;

    @Override
    public void evaluate(Class<?> clazz, Map<String, Integer> tests, Map<String, String> feedback) {
        for (Method method : clazz.getDeclaredMethods()) {
            if ("generateChatBotLLM".equals(method.getName())) {
                Class<?>[] parameterTypes = method.getParameterTypes();
                if (parameterTypes.length == 1 && parameterTypes[0] == int.class) {
                    if (method.getReturnType() != String.class) {
                        feedback.put("Method - generateChatBotLLM", "Name, return type and parameters correct");
                        tests.put("Method - generateChatBotLLM", 7);
                    } else {
                        feedback.put("Method - generateChatBotLLM", "Name and parameters correct but return type incorrect");
                        tests.put("Method - generateChatBotLLM", 0);
                    }
                }
            }
        }
    }
`

### Benefits 
* Consistency: Ensures all evaluation strategies follow the same structure, making the codebase easier to understand and maintain.

* Flexibility: Concrete implementations can customize the evaluate method while adhering to the overall template.

* Reusability: The common interface allows switching or adding new evaluation strategies without modifying existing code.

***


## Conformance to SOLID:

### Single Responsibility Principle (SRP)- A class should have only one reason to change.

The PDFGenerator class is focused on generating PDF reports and encapsulating the responsibility of creating PDF documents.

`public void generateInvalidReport(String comment, Path filePath) {
        try (PDDocument document = new PDDocument()) {
            PDPage page = new PDPage();
            document.addPage(page);

            try (PDPageContentStream contentStream = new PDPageContentStream(document, page)) {
                contentStream.setFont(new PDType1Font(Standard14Fonts.FontName.HELVETICA_BOLD), 18);
                contentStream.beginText();
                contentStream.setLeading(14.5f);
                contentStream.newLineAtOffset(50, 750);

                contentStream.showText("Evaluation Report");
                contentStream.newLine();
                contentStream.showText(comment);
                contentStream.setFont(new PDType1Font(Standard14Fonts.FontName.HELVETICA), 12);
                contentStream.newLine();

                int totalScore = 0;

                contentStream.showText("======================================");
                contentStream.newLine();

                contentStream.showText("Total Score: " + totalScore);
                contentStream.endText();
            }

            document.save(filePath.toFile());
            System.out.println("PDF generated" );

        } catch (IOException e) {
            System.err.println("Error generating PDF" );
        }
    }`

### Open/Closed Principle (OCP) - Classes should be open for extension but closed for modification.

How it was adhered to:

The EvaluationStrategy interface makes it easy to extend functionality by adding new strategies like ChatBotSimulationStrategy, without altering existing code which prevents disruptions to the existing system while accommodating new features.

`public interface EvaluationStrategy {`
    `void evaluate(Class<?> clazz, Map<String, Integer> tests, Map<String, String> feedback);`
    `Map<String, String> getFeedback(); `
    `Map<String, Integer> getTests();`
`}`

` public ChatBotStrategy(Map<String, Integer> tests, Map<String, String> feedback) {`
        `this.tests = tests;`
        `this.feedback = feedback;`
    `}`


    `public void evaluate(Class<?> clazz, Map<String, Integer> tests, Map<String, String> feedback) {`
`}`

### Liskov Substitution Principle (LSP)

How it was adhered to: 

The ChatBotStrategy can replace EvaluationStrategy wherever it's used resulting in no behavioral changes and substitution preserves functionality.

`public class ChatBotStrategy implements EvaluationStrategy{`
    `private Map<String, Integer> tests;`
    `private Map<String, String> feedback;`

    `public ChatBotStrategy(Map<String, Integer> tests, Map<String, String> feedback) {`
        `this.tests = tests;`
        `this.feedback = feedback;`
    `}`
`}`

### Interface Segregation Principle (ISP) - clients should not be forced to depend on interfaces they do not use.

How it is adhered to:

The ConsoleLoggerObserver class implements the observer but focuses on logging to the console, adhering to the specific responsibility of logging. ConsoleLoggerObserver only implements the required functionality.

`public class ConsoleLoggerObserver implements EvaluationObserver {`
    `@Override`
    `public void onEvaluationStart(String className) {`
        `System.out.println("Starting evaluation of Class: " + className + "...");`
    `}`

    `@Override`
    `public void onEvaluationComplete(String className) {`
        `System.out.println("...Completed evaluation of Class: " + className);`
    `}`
`}`

### Dependency Inversion Principle (DIP) - high-level modules should not depend on low-level modules

The JavaEvaluator class depends on the EvaluationObserver interface for notifying observers about updates. Therefore JavaEvaluator is not tightly coupled to a specific observer like ConsoleLoggerObserver. Instead, it depends on an abstraction class EvaluationObserver.


`JavaEvaluator evaluator = new JavaEvaluator();
 evaluator.addObserver(new ConsoleLoggerObserver());`


***

## Class Diagram

![image](https://github.com/user-attachments/assets/fcac3118-843f-45fd-90b2-292acfff5203)


[uml class diagram](https://lucid.app/lucidchart/46fd704d-c6a8-4130-b59b-896184d346d0/edit?viewport_loc=-3728%2C-1598%2C3410%2C1526%2C0_0&invitationId=inv_b7ce0756-4321-44d5-9a70-ad24c9905886)