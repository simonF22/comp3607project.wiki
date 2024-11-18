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

Flexibility: Different chatbot tasks (like generating scripts or evaluating performance) are handled by their own strategies (ChatBotGeneratorStrategy and ChatBotPlatformStrategy). This makes it easy to switch between tasks or add new ones (e.g., a ChatBotSimulationStrategy) without changing the existing code.

Code Reuse: Shared logic, like input handling or validation, can be reused in multiple strategies while task-specific logic is kept separate.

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

Real-Time Feedback: Observers like ConsoleLoggerObserver provide immediate updates about the progress of chatbot evaluations. This is especially useful for debugging and monitoring long-running tasks.

Loosely Coupled Notifications: The evaluation logic doesn’t need to know the details of how notifications are handled. It simply sends updates, and the observers (like the logger) decide how to handle them.

## 3. Factory Pattern