# Change Collision Target to Viewport in Blazor Tooltip

## Project Overview
This sample demonstrates how to change the collision target to the viewport in the Syncfusion [Blazor Tooltip](https://www.syncfusion.com/blazor-components/blazor-tooltip) component. The tooltip is attached to a button and stays within the visible area of the browser window when it is displayed.

## Features
- Uses the Syncfusion Blazor `SfTooltip` component to show a tooltip for a button.
- Sets the tooltip target to the `SfButton` through the `Target` property.
- Displays the tooltip text through the `Content` property.
- Positions the tooltip at the top center of the button using the `Position` property.
- Enables the `WindowCollision` property so the tooltip is kept inside the viewport.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/Change-collision-target-to-viewport-in-Blazor-Tooltip.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the solution file:

   `ChangeCollisionTarget.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `ChangeCollisionTarget`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the tooltip is displayed within the viewport when hovering over the button.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd Change-collision-target-to-viewport-in-Blazor-Tooltip
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the tooltip is displayed within the viewport when hovering over the button.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Tooltip position documentation](https://blazor.syncfusion.com/documentation/tooltip/position#change-collision-target-to-viewport-when-setting-target)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
