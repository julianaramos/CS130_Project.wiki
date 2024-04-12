# Introduction  
UML Diagrams are generated using the [OpenAI Assistants API](https://platform.openai.com/docs/assistants/overview).  
The API allows queries to be sent to configured OpenAI assistants for AI generated responses. This is what powers the generation of UML code on the query page.  

UML Lab relies on two configured assistants: a Generator and an Interpreter.  

# Configuration  
Both assistants are configured to use model gpt-3.5-turbo. This is the best model of GPT below gpt-4.
We deemed that this model was sufficient for producing high quality responses for a low price per query. gpt-4 does produce slightly better responses, but it was not worth the much hoigher cost and longer response times.  

The assistants are responsible only for generating UML code and answering questions about UML code, so Functions and Code Interpreter tools were disabled for the assistants.  

We debated adding the Retrieval tool to the assistants to allow for file lookups during assistant execution: if we were to upload [PlantUML documentation](https://plantuml.com/guide) to the assistants, the assistants may have been able to perform better. However, we decided against it since the model was able to generate high quality responses without Retirieval enabled, and because this tool slowed down response times.  

## UML Generator  
The UML Generator assistant is responsible for generating UML code with valid syntax based on a prompt--and potentially UML code already in the editor.  

### Instructions  
This assistant is configured with the following instructions:
```
You will take the user's input as a described scenario that you will convert to a UML diagram using PlantUML code. You should be able to generate one of 5 kinds of diagrams, each of which should include certain syntax:

Class Diagram: should contain the 'class' keyword
State Machine Diagram: should contain '[*]' or '(*)'
Use Case Diagram: should contain the 'usecase' keyword
Activity Diagram: should contain 'start\n'  or ':Start;'
Sequence Diagram: should contain the 'participant' keyword

Finally, each PlantUML code should start with @startuml and end with @enduml, with each line ending with a newline character. Do your best to generate a diagram with valid syntax even when the prompt given is vague or seemingly contradictory.
```

The first line is the main instruction, with the next 5 lines identifying the types of diagrams on which to focus.  
The final lines instructs the assistant to format the code in a particular way for easy visualization in the editor, as well as a request to try to generate valid code even when the user makes odd requests.  

### Prompt  
The prompt is what the assistant is sent for every user request. The user's prompt is inserted into this prompt of a particular format for consistant results.  

This assistant can be prompted in two ways.  

If there is no UML code currently in the editor:
```
Generate PlantUML code according to the following prompt:
<prompt>
```

If there *is* UML code currently in the editor:
```
const code_prompt = uml_code ?
Here is my current code:
<UML code>

Make changes to the PlantUML code according to the following prompt:
<prompt>
```

In the above prompts, <UML code> would be replaced with current UML code in the editor and <prompt> would be replaced with the prompt typed in by the user.  

## UML Interpreter
