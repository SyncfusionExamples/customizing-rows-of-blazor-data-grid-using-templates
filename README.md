# Customizing Rows of Blazor Data Grid Using Templates

## Overview

This sample demonstrates how to customize the appearance of records in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) by using a Row Template. Instead of displaying data using the default row rendering behavior, the DataGrid renders each row through a customized template that allows rich layouts, custom styling, images, and additional business information to be displayed within a single row. This approach is useful when creating card-like row presentations, employee directories, product catalogs, customer profiles, or other scenarios that require enhanced visual representation beyond standard tabular cells.

## Features

- Uses the Syncfusion Blazor DataGrid component to display structured data.
- Implements a custom `RowTemplate` to completely control how each data record is rendered.
- Demonstrates rendering multiple fields within a single customized row layout.
- Shows how images, text blocks, and additional record details can be displayed within the row template.
- Replaces the default DataGrid row appearance with a fully customized UI structure.
- Demonstrates template-driven rendering while preserving DataGrid functionality.
- Provides a practical example of building rich and visually appealing row layouts.
- Shows how business data can be organized and presented using custom HTML and CSS within the row template.
- Serves as a reference implementation for advanced row customization scenarios in Syncfusion Blazor DataGrid applications.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomGridRowSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomGridRowSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project Structure

- `Pages/Home.razor` — contains the Syncfusion Blazor DataGrid implementation, custom RowTemplate definition, sample data binding configuration, and row rendering logic.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid Row Template documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/row-template

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
