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

**Speech to Text**
- Corpora.cs
    - Change the name of `Corpora` field to `_Corpora`
- Word.cs
    - Change the name of `Word` field to `_Word`
- Words.cs
    - Change the name of `Words` field to `_Words`
- Add any new handwritten functionality to `ISpeechToTextServiceExtension.cs` and `SpeechToTextServiceExtension.cs`

**Text to Speech**
- TextToSpeechService.cs
    - Add `using System.Collections.Gneric;` to the using statements
    - Remove the following lines from the `Synthesize` operation:
      ```
      if(result == null)
          result = new System.IO.Stream();
      result.CustomData = request.CustomData;
      ```
    - In the `Synthesize` operation, replace `request.WithHeader("Accept", accept);` with `request.WithArgument("accept", accept);`

- Pronunciation.cs
    - Change the name of `Pronunciation` field to `_Pronunciation`
- Word.cs
    - Change the name of `Word` field to `_Word`
- Voices.cs
    - Change the name of `Voices` field to `_Voices`
- Translation.cs
    - Change the name of `Translation` field to `_Translation`
- Text.cs
    - Change the name of `Text` field to `_Text`
- Words.cs
    - Change the name of `Words` field to `_Words`

**Visual Recognition**
- IVisualRecognitionService.cs
    - Add `using System.Collections.Gneric;` to the using statements
    - Remove `CreateModel`, `UpdateModel` and `GetCoreMlModel` operations (they are handwritten)
- VisualRecognitionService.cs
    - Add `using System.Collections.Gneric;` to the using statements
    - Remove `CreateModel`, `UpdateModel` and `GetCoreMlModel` operations (they are handwritten)
- Classifiers.cs
    - Rename `Classifiers` field to `_Classifiers`
- Add any new handwritten functionality to `IVisualRecognitionServiceExtension.cs` and `VisualRecognitionServiceExtension.cs`

