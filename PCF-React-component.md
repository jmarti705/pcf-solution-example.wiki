## Steps

___

### 1. Create code component in CLI tool

    parameters
    namespace : namespace for your component name : name of your component template : field or dataset (we will be using field type this Sample)

    pac pcf init --namespace --name --template

    Run the following the command to create your component
    >..\pcf-solution-example> mkdir ReactSampleComponent <br>
    >..\pcf-solution-example> cd .\ReactSampleComponent\
    >..\pcf-solution-example\ReactSampleComponent> pac pcf init --namespace ReactSample --name ReactSampleDataset --template dataset

### 2. Navigate to the root folder (this case it is pcf-solution-example) Run npm install

    >..\pcf-solution-example> cd .\ReactSampleDataset\
    >..\pcf-solution-example\ReactSampleDataset> npm install 

### 3. Install React package from NPM

    Navigate to the component root (..\pcf-solution-example\ReactSampleComponent) and install **react, react-dom, office-ui-fabric-react**
    NOTE: Verify versions react 16.8.4 and react-dom 16.8.2
    >..\pcf-solution-example\ReactSampleComponent> npm install react react-dom office-ui-fabric-react <br>
    >..\pcf-solution-example\ReactSampleComponent> npm install @types/react --save-dev <br>
    >..\pcf-solution-example\ReactSampleComponent> npm install @types/react-dom --save-dev

### 4. Create List Component from Fabric UI and add Component code

    >..\pcf-solution-example\ReactSampleComponent> mkdir components <br>
    >..\pcf-solution-example\ReactSampleComponent> cd .\components\ <br>
    >..\pcf-solution-example\ReactSampleComponent> type nul > detailsListExample.tsx 

### 5. Add code to DetailsListExample.ts

```typescript
import * as React from 'react';
import { DetailsList, DetailsListLayoutMode, MarqueeSelection ,Selection, IColumn, TextField, ITextFieldStyles, Text } from 'office-ui-fabric-react';
 
export interface IDetailsListBasicExampleItem {
  key: number;
  name: string;
  value: number;
  type: string;
}
 
export interface IDetailsListBasicExampleState {
  items: IDetailsListBasicExampleItem[];
  selectionDetails: string;
}
 
export class DetailsListBasicExample extends React.Component<{}, IDetailsListBasicExampleState> {
  private _selection: Selection;
  private _allItems: IDetailsListBasicExampleItem[];
  private _columns: IColumn[];
 
  constructor(props: {}) {
    super(props);
 
    this._selection = new Selection({
      onSelectionChanged: () => this.setState({ selectionDetails: this._getSelectionDetails() }),
    });
 
    // Populate with items for demos.
    this._allItems = [];
    for (let i = 0; i < 200; i++) {
      this._allItems.push({
        key: i,
        name: 'Item ' + i,
        value: i,
        type: i % 2 == 0 ? "EVEN" : "ODD"
      });
    }
 
    this._columns = [
      { key: 'column1', name: 'Name', fieldName: 'name', minWidth: 100, maxWidth: 200, isResizable: true },
      { key: 'column2', name: 'Value', fieldName: 'value', minWidth: 100, maxWidth: 200, isResizable: true },
      { key: 'column3', name: 'Type', fieldName: 'type', minWidth: 100, isResizable: true }
    ];
 
    this.state = {
      items: this._allItems,
      selectionDetails: this._getSelectionDetails(),
    };
  }
 
  public render(): JSX.Element {
    const { items, selectionDetails } = this.state;
 
    return (
      <div>
        <div className="">{selectionDetails}</div>
        <Text>
          Note: While focusing a row, pressing enter or double clicking will execute onItemInvoked, which in this
          example will show an alert.
        </Text>
 
        <TextField
          className=""
          label="Filter by name:"
          onChange={this._onFilter}
        />
 
        <MarqueeSelection selection={this._selection}>
          <DetailsList
            items={items}
            columns={this._columns}
            setKey="set"
            layoutMode={DetailsListLayoutMode.justified}
            selection={this._selection}
            selectionPreservedOnEmptyClick={true}
            ariaLabelForSelectionColumn="Toggle selection"
            ariaLabelForSelectAllCheckbox="Toggle selection for all items"
            checkButtonAriaLabel="select row"
            onItemInvoked={this._onItemInvoked}
          />
        </MarqueeSelection>
      </div>
    );
  }
 
  private _getSelectionDetails(): string {
    const selectionCount = this._selection.getSelectedCount();
 
    switch (selectionCount) {
      case 0:
        return 'No items selected';
      case 1:
        return '1 item selected: ' + (this._selection.getSelection()[0] as IDetailsListBasicExampleItem).name;
      default:
        return `${selectionCount} items selected`;
    }
  }
 
  private _onFilter : any = (ev: React.FormEvent<HTMLInputElement | HTMLTextAreaElement>, text: string): void => {
    this.setState({
      items: text ? this._allItems.filter(i => i.name.toLowerCase().indexOf(text) > -1) : this._allItems,
    });
  };
 
  private _onItemInvoked = (item: IDetailsListBasicExampleItem): void => {
    alert(`Item invoked: ${item.name}`);
  };
}

```

### 6. Add import statements to our Component **index.ts** file

    Navigate to ..\pcf-solution-example\ReactSampleComponent\ReactSampleDataset\index.ts and add imports to the top of the file. Also add component properties **context** and **container** after the component declaration

    In the **init** method update the **context** and **container** properties and add **ReactDOM.render(...)** to render the component

```typescript
import {IInputs, IOutputs} from "./generated/ManifestTypes";
import DataSetInterfaces = ComponentFramework.PropertyHelper.DataSetApi;
type DataSet = ComponentFramework.PropertyTypes.DataSet;

import * as React from "react";
import * as ReactDOM from "react-dom";
import { DetailsListBasicExample } from "./components/DetailsListExample";

export class ReactSampleDataset implements ComponentFramework.StandardControl<IInputs, IOutputs> {
    context : ComponentFramework.Context<IInputs>;
    container : HTMLDivElement;
    props : any = {};
    /**
     * Empty constructor.
     */
    constructor()
    {

    }

    /**
     * Used to initialize the control instance. Controls can kick off remote server calls and other initialization actions here.
     * Data-set values are not initialized here, use updateView.
     * @param context The entire property bag available to control via Context Object; It contains values as set up by the customizer mapped to property names defined in the manifest, as well as utility functions.
     * @param notifyOutputChanged A callback method to alert the framework that the control has new outputs ready to be retrieved asynchronously.
     * @param state A piece of data that persists in one session for a single user. Can be set at any point in a controls life cycle by calling 'setControlState' in the Mode interface.
     * @param container If a control is marked control-type='standard', it will receive an empty div element within which it can render its content.
     */
    public init(context: ComponentFramework.Context<IInputs>, notifyOutputChanged: () => void, state: ComponentFramework.Dictionary, container:HTMLDivElement): void
    {
        // Add control initialization code
        this.context = context;
        this.container = container;

        ReactDOM.render(
            React.createElement(
                DetailsListBasicExample,
                this.props
            ),
            this.container
        )
    }
...
```

### 7. Build Component

    Run npm run build from the component root
    >..\pcf-solution-example\ReactSampleComponent> npm run build

    Run npm start to test locally
    >..\pcf-solution-example\ReactSampleComponent> npm start Code image from VS code

___

## MS Docs 
*   [Fluent UI - Controls - React - DetailsList - Basic](https://developer.microsoft.com/en-us/fluentui#/controls/web/detailslist/basic)
*   [Create your first component using Power Apps Component Framework in Microsoft Dataverse - Power Apps](https://learn.microsoft.com/en-us/power-apps/developer/component-framework/implementing-controls-using-typescript)