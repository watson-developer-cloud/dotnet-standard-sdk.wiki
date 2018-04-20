After generating the Watson .NET Standard SDK, the following revisions will need to be made.

**Assistant & Conversation**
- AssistantService.cs
    - Change `MessageRequest` arg name to `messageRequest`. Change the variable name in WithBody in the operation as well.
    - Refactor`/dialogNodes/{dialogNode}` in the operation paths to `/dialog_nodes/{dialogNode}`
- MessageRequest.cs
    - Change `Context` in MessageRequest.cs to `dynamic`.

**Discovery**
- Expansions.cs
    - Refactor `Expansions` to `_Expansions`

**Language Translator**
- LanguageTranslatorService.cs
    - Add `using System.Collections.Gneric;` to the using statements
    - Change `TranslateRequest` arg name to `translateRequest`. Change the variable name in the null check and WithBody in the operation as well.
- ILanguageTranslatorService.cs
    - Add `using System.Collections.Gneric;` to the using statements

**Natural Language Understanding**
- INaturalLanguageUnderstandingService.cs
    - Add `using System.Collections.Gneric;` to the using statements
- NaturalLanguageUnderstandingService.cs
    - Add `using System.Collections.Gneric;` to the using statements

**Personality Insights**
- IPersonalityInsights.cs
    - Add `using System.Collections.Gneric;` to the using statements
- PersonalityInsights.cs
    - Add `using System.Collections.Gneric;` to the using statements

**Visual Recognition**
- IVisualRecognitionService.cs
    - Add `using System.Collections.Gneric;` to the using statements
- VisualRecognitionService.cs
    - Add `using System.Collections.Gneric;` to the using statements
    - Remove the following lines from the `GetCoreMlModel` operation
    ```
    if(result == null)
        result = new System.IO.Stream();
    result.CustomData = request.CustomData;
    ```
- Classifiers.cs
    - Rename `Classifiers` field to `_Classifiers`
- Add any new handwritten functionality to `IVisualRecognitionServiceExtension.cs` and `VisualRecognitionServiceExtension.cs` 