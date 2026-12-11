# RightRule Developer User Guide

## What RightRule does

RightRule is a .NET rule engine for registering decision rules, evaluating those rules against application data, and returning the resulting decisions and related data. RightRule Developer is a Windows desktop workbench for building and trying out that setup with simulated data before integrating it into an application.

The app uses the `RightRule` NuGet package as its rule engine and `RightRule_CodeGen` to generate C# registration source. In a real application solution, the RightRule package runs against data registered by that application. A RightRule Developer session is a separate, local simulation: it holds named datasets, rules grouped into contexts, and default rules, then registers them with a RightRule session so you can exercise the engine without changing your application.

## Start a session

Use **File → New RightRule session** to enter a session name and optional description. The name is also used as the session folder name. Before creation, the app shows the RightRule options that will be used. Use **File → Load RightRule session** to reopen a saved session. The current session is saved as JSON at:

```text
%LOCALAPPDATA%\RightRule Developer\Sessions\<session name>\session.json
```

Use **File → Save session** to save changes. The app marks edited sessions as unsaved and asks whether to save when you switch sessions or close the app. **File → Remove RightRule session** permanently removes a selected session folder after confirmation.

## Work with simulated data

A dataset is a named collection of data items. Each item has a name and a value, for example `Age=30` or `FirstName="John"`.

- **Edit → Create dataset and data items** creates a dataset and its initial items together. Enter one `name=value` pair per line. Values that parse as JSON keep their JSON type (for example, `30`, `true`, `null`, arrays, or objects); other text is stored as a string.
- **Edit → Add data item to selected dataset** adds an item to a chosen dataset.
- **Edit → Edit selected dataset** replaces the selected dataset's item list. Choose one dataset in the Dataset selector first.
- The Registered Data table shows dataset name, item name, and value. Use the row context menu or double-click a row to edit it; the context menu also provides deletion. Removing the last item removes the dataset.
- Choose a dataset or **(all datasets)** in the Dataset selector to filter the table.

## Create and manage rules

Rules belong to a **context**. A context groups rules that are considered together during evaluation. Rule statements refer to registered data items, for example `Customer.Age >= 18` (the exact expression syntax and available operators depend on the RightRule library and loaded operators).

Use **Edit → Create rule** or the rules table context menu. A rule has these fields:

- **Context**: the group in which the rule is registered.
- **Rule name**: a label shown in the app and evaluation results.
- **Statement**: the condition to evaluate against registered data.
- **Decision**: the decision value returned when the rule applies.
- **DecisionData**: optional JSON text associated with the decision.
- **OptionalData**: optional additional rule data.

Rule numbers are assigned automatically within each context. The **Check syntax** button checks whether the statement parses. **Check data** checks the statement against the current session data. Select a rule and use its context menu or double-click it to edit or delete it.

A **default rule** is registered for a context as a fallback decision and has no statement. Create one with **Edit → Create default rule** or the rules context menu. Each context has one default rule; creating another replaces the existing default for that context.

The Registered Rules table can be filtered by context using the Context selector. Choose **(all contexts)** to show all registered rules.

## Apply rules and read results

Choose a context (or **(all contexts)**) in the Context selector. Choose an evaluation method beside **Apply rules**, then run it:

- **Single** calls the engine's single-rule application operation for each selected context.
- **First** evaluates using the engine's FIRST evaluation mode.
- **Any** evaluates using ANY mode.
- **All** evaluates using ALL mode.

The exact stopping and aggregation behavior for FIRST, ANY, and ALL is defined by the RightRule library. The Activity and results panel records each returned status, rule name, decision, result, decision data, whether a statement was applied, and any message. Use the clear button or panel context menu to clear the activity log; clearing the log does not change the session data or rules.

## Configure RightRule options and operators

Use **File → RightRule options** to configure the engine:

- **Enable data checks** turns library data validation on or off.
- **Enable diagnostics** turns diagnostic output on or off.
- **Load default operators** enables the built-in operator set. The names box can restrict which defaults load; leave it blank to load all.
- **Load custom operators** enables operators supplied through a custom operator configuration. The names box can restrict which custom operators load; leave it blank to load all.
- **Custom operator configuration path** selects the JSON file describing custom operator assemblies.

Options are stored at:

```text
%LOCALAPPDATA%\RightRule Developer\RightRuleOptions.json
```

Saving options applies them to the active session. The default custom-operator configuration is under the app output folder at `Operators\CustomOperators\customoperatorconfig.json`. The shipped configuration lists `Exists`, `DayOfWeek`, and `StrEquals`; the associated assemblies are copied into the output folder when the app is built or published. Use **Help → Loaded operators and aliases** to see the operators actually loaded for the active session and their aliases. Use **Help → About RightRule Developer** to see the RightRule, RightRule.System.Common, and RightRule_CodeGen versions.

## Generate C# registration code

The **Code Gen** menu creates source code for using the session setup in an application that references the RightRule packages:

- **Generate for Rule Registration** generates rule registration source for all contexts or one selected context.
- **Generate for Data Registration** generates data registration source for all datasets or one selected dataset.

In the generator window, choose **Generate source code**, then copy the source or save it as a `.cs` file. Review and integrate the generated source into your application solution, which must provide the appropriate RightRule package references and application-specific wiring.

## Export JSON

Use **Export → Export rules to file** to export rules and default rules, or **Export → Export data to file** to export datasets and items. Each export can write one JSON file containing everything or separate files grouped by context (rules) or dataset (data). The `ExportSamples` folder in the repository contains sample rule and data JSON shapes.

## Typical workflow

1. Create or load a session.
2. Add datasets and representative test values.
3. Register rules for one or more contexts, and add a default rule where useful.
4. Check rule syntax and data, then apply rules with the desired evaluation method.
5. Review the results and adjust the rules or data.
6. Save the session, export JSON, or generate registration source for your application.
