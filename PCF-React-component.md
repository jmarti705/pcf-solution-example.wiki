1.Create code component in CLI tool
parameters
namespace : namespace for your component name : name of your component template : field or dataset (we will be using field type this Sample)

pac pcf init --namespace --name --template

Run the following the command to create your component
>..\pcf-solution-example> mkdir ReactSampleComponent
>..\pcf-solution-example> cd .\ReactSampleComponent\
>..\pcf-solution-example\ReactSampleComponent> pac pcf init --namespace ReactSample --name ReactSampleDataset --template dataset

Navigate to the root folder (this case it is pcf-solution-example) Run npm install
>..\pcf-solution-example> cd .\ReactSampleDataset\
>..\pcf-solution-example\ReactSampleDataset> npm install 

2. Install React package from NPM
Navigate to the component root (..\pcf-solution-example\ReactSampleComponent) and install **react, react-dom, office-ui-fabric-react**
NOTE: Verify versions react 16.8.4 and react-dom 16.8.2
>..\pcf-solution-example\ReactSampleComponent> npm install react react-dom office-ui-fabric-react
>..\pcf-solution-example\ReactSampleComponent> npm install @types/react --save-dev
>..\pcf-solution-example\ReactSampleComponent> npm install @types/react-dom --save-dev


3. Add import statements to our Component **index.ts** file
Navigate to ..\pcf-solution-example\ReactSampleComponent\ReactSampleDataset\index.ts and add imports to the top of the file. Also add component properties **container** and **container** after the component declaration

```typescript
import {IInputs, IOutputs} from "./generated/ManifestTypes";
import DataSetInterfaces = ComponentFramework.PropertyHelper.DataSetApi;

import * as React from "react";
import * as ReactDOM from "react-dom";
import { Fabric } from 'office-ui-fabric-react/lib/Fabric';

type DataSet = ComponentFramework.PropertyTypes.DataSet;

export class ReactSampleDataset implements ComponentFramework.StandardControl<IInputs, IOutputs> {
    context : ComponentFramework.Context<IInputs>;
    container : HTMLDivElement;
    /**
     * Empty constructor.
     */
    constructor()
    {

    }
```
4. Create List Component from Fabric UI and add Component code
>..\pcf-solution-example\ReactSampleComponent> mkdir components
>..\pcf-solution-example\ReactSampleComponent> type nul > detailsList.tsx 

Add import statements for component and add sample data
```typescript

```

3. Build Component
Run npm run build from the component root

..\pcf-solution-example> npm run build

Run npm run build from the component root

..\pcf-solution-example> npm run build

Run npm start to test locally

..\pcf-solution-example> npm start Code image from VS code