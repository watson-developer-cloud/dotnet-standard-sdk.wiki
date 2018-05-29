After generating the Watson .NET Standard SDK, the following revisions will need to be made.

**Assistant & Conversation**
- AssistantService.cs
    - Refactor`/dialogNodes/{dialogNode}` in the operation paths to `/dialog_nodes/{dialogNode}`
- MessageRequest.cs
    - Change `Context` in MessageRequest.cs to `dynamic`.

**Discovery**
- Expansions.cs
    - Refactor `Expansions` to `_Expansions`

**Personality Insights**
- PersonalityInsightsService.cs
    - Remove the following lines from the `ProfileAsCsv` operation:
      ```
      if(result == null)
          result = new System.IO.FileStream();
      result.CustomData = restRequest.CustomData;
      ```

**Speech to Text**
- SpeechToTextService.cs
    - In `TrainAcousticModel()` add the following line before setting the `result`
        ```
        restRequest.WithArgument("force", true);
        ```
- Corpora.cs
    - Change the name of `Corpora` field to `_Corpora`
- Word.cs
    - Change the name of `Word` field to `_Word`
- Words.cs
    - Change the name of `Words` field to `_Words`
- SpeechRecognitionAlternative.cs
    - For `Timestamps` and `WordConfidence` change the type from `List<string>` to `string[][]`
- Add any new handwritten functionality to `ISpeechToTextServiceExtension.cs` and `SpeechToTextServiceExtension.cs`

**Text to Speech**
- TextToSpeechService.cs
    - Remove the following lines from the `Synthesize` operation:
      ```
      if(result == null)
          result = new System.IO.Stream();
      result.CustomData = request.CustomData;
      ```
    - In the `Synthesize` operation, replace `restRequest.WithHeader("Accept", accept);` with `restRequest.WithArgument("accept", accept);`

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
    - Remove `CreateModel`, `UpdateModel` and `GetCoreMlModel` operations (they are handwritten)
- VisualRecognitionService.cs
    - Remove `CreateModel`, `UpdateModel` and `GetCoreMlModel` operations (they are handwritten)
- Classifiers.cs
    - Rename `Classifiers` field to `_Classifiers`
- Add any new handwritten functionality to `IVisualRecognitionServiceExtension.cs` and `VisualRecognitionServiceExtension.cs`

