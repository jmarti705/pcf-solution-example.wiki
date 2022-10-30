## Steps 

___

### 1.Create code component in CLI tool

#### parameters 

**namespace** : namespace for your component
**name** : name of your component 
**template** : field or dataset (we will be using field type this Sample)

*pac pcf init --namespace <specify your namespace here> --name <Name of the code component> --template <component type>*

Run the following the command to create your component
> ..\pcf-solution-example> mkdir SampleComponent <br>
> ..\pcf-solution-example> cd .\SampleComponent\ <br>
> ..\pcf-solution-example\SampleComponent> pac pcf init --namespace Sample --name SampleField --template field

Navigate to the root folder (this case it is ..\SampleField)
Run npm install 
> ..\pcf-solution-example\SampleComponent\SampleField> npm install
![VS Code example](https://github.com/jmarti705/pcf-solution-example/blob/main/img/1.png)

### 2. Add "Hello World" Content to Component (..\pcf-solution-example\SampleComponent\SampleField\index.ts)

Navigate to the component **index.ts** file and make the following changes to render **"Hello World"** text in the component

After the class declaration add properties for **context** and **container** 

```typescript
export class SampleField implements ComponentFramework.StandardControl<IInputs, IOutputs> {
    // Add component properties
    context : ComponentFramework.Context\<IInputs\>;
    container : HTMLDivElement;
    /**
    * Empty constructor.
    */
   ...
```

After the **init** function update the component properties and add **'Hello World'** to **container.innerText** value 

```typescript
public init(context: ComponentFramework.Context<IInputs>, notifyOutputChanged: () => void, state: ComponentFramework.Dictionary, container:HTMLDivElement): void
    {
        // Add control initialization code
        // Update component properties
        this.context = context;
        this.container = container;
        // Add Hello World text content
        this.container.innerText = 'Hello World!';
    }`
```
### 3. Build Component 

Run **npm run build** from the component root
> ..\pcf-solution-example\SampleComponent> npm run build

Run **npm run build** from the component root
> ..\pcf-solution-example\SampleComponent> npm run build

Run **npm start** to test locally 
> ..\pcf-solution-example\SampleComponent> npm start
> ![Code image from VS code](https://github.com/jmarti705/pcf-solution-example/blob/main/img/4.png)

___

## MS Docs 
[Create your first component using Power Apps Component Framework in Microsoft Dataverse - Power Apps](https://learn.microsoft.com/en-us/power-apps/developer/component-framework/implementing-controls-using-typescript)