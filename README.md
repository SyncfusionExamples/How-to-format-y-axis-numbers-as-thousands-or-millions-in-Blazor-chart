# Format Y-Axis Numbers as Thousands or Millions in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to customize Y-axis label rendering in a Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) component. The chart displays large numeric values and uses the [`OnAxisLabelRender`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartEvents.html#Syncfusion_Blazor_Charts_ChartEvents_OnAxisLabelRender) event to intercept and modify axis labels before they are rendered. By converting raw values into abbreviated formats such as millions (`M`), the chart becomes easier to read and interpret, especially for financial, sales, and analytical datasets containing large numbers.

The implementation uses a column chart bound to a collection of date-based data points. During axis label rendering, the sample evaluates Y-axis labels and updates the displayed text dynamically, ensuring a clean and user-friendly presentation without changing the underlying data source.

## Features

- **Custom number formatting** - Demonstrates how to format Y-axis values using compact number representations such as thousands (K) and millions (M).
- **Readable axis labels** - Improves chart readability by displaying large numeric values in a concise and user-friendly format.
- **Automatic value scaling** - Reduces visual clutter by shortening large numbers without losing their meaning.
- **Financial data visualization** - Effectively presents revenue, profit, sales, and other high-volume metrics using abbreviated formats.
- **Custom axis label formatting** - Shows how to apply custom formatting logic to axis labels based on business requirements.
- **Enhanced data interpretation** - Helps users quickly understand large values without reading lengthy numeric labels.
- **Professional Chart presentation** - Creates clean and modern dashboards by displaying values such as 25K, 1.2M, and 5.8B.
- **Flexible formatting options** - Supports tailoring number formats for different reporting and analytical scenarios.
- **Syncfusion Chart integration** - Showcases Y-axis label formatting capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`YaxisFormat.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `YaxisFormat.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Sales Comparison">

    <ChartPrimaryXAxis IntervalType="IntervalType.Years" ValueType="Syncfusion.Blazor.Charts.ValueType.DateTime" LabelPlacement="LabelPlacement.BetweenTicks"/>

    <ChartEvents OnAxisLabelRender="@LabelRender"></ChartEvents>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@Data" XName="X" YName="Y" Type="ChartSeriesType.Column"/>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public DateTime X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> Data = new List<ChartData>
    {
          new ChartData{ X = new DateTime(2005, 01, 01), Y= 7000000 },
          new ChartData{ X = new DateTime(2006, 01, 01), Y= 5000000 },
          new ChartData{ X = new DateTime(2007, 01, 01), Y= 3000000 },
          new ChartData{ X = new DateTime(2008, 01, 01), Y= 4000000 },
          new ChartData{ X = new DateTime(2009, 01, 01), Y= 8000000 },
          new ChartData{ X = new DateTime(2010, 01, 01), Y= 5000000 },
          new ChartData{ X = new DateTime(2011, 01, 01), Y= 7300000 },
          new ChartData{ X = new DateTime(2012, 01, 01), Y= 9000000 },           
    };

    public void LabelRender(AxisLabelRenderEventArgs args)
    {
        if(args.Axis.Name == "PrimaryYAxis")
        {
            double temp = Convert.ToDouble(args.Text);
            args.Text = (temp / 1000000).ToString() + "M";
        }
    }
}

```

The following image screenshot illustrates the output of the above code snippet.

**Output:**

![](/Y-axis-format-to-Millions.png)

## Conclusion

We hope you enjoyed learning how to format y-axis label into thousands and millions in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!
