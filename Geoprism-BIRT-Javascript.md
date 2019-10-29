### Hide a chart based on the selected categoy

Click on the chart.  In the properties panel, select visibility.  Check the Hide Element checkbox.  Click the javascript syntax button next to the expression input.  Use the following code:

<pre>params["category"].value == null || params["category"].value == '' || params["category"].value == '855' </pre>

### Dynamically set the chart title

<pre>function beforeGeneration( chart, icsc )</pre>

<pre>{</pre>

<pre>  var title = icsc.getExternalContext().getScriptable().getParameterValue("categoryLabel");</pre>

<pre>  chart.getTitle().getLabel().getCaption().setValue("Sales and Earnings over time for " + title);</pre>

}

### Dynamically set the chart height based upon the number of series

<pre>function beforeGeneration( chart, icsc )</pre>

<pre>{</pre>

<pre>  var reportContext = icsc.getExternalContext().getScriptable();</pre>

     // Dynamically size the height of a chart based upon the number of values

<pre>  var xAxis = chart.getBaseAxes()[0];</pre>

<pre>  var yAxis = chart.getOrthogonalAxes( xAxis, true )[0];        </pre>

<pre>  var definition = yAxis.getSeriesDefinitions().get(0);</pre>

<pre>  var allSeries = definition.getRunTimeSeries();</pre>

<pre>  if(allSeries.size() > 0)</pre>

<pre>  {            </pre>

<pre>    var series = allSeries[0];</pre>

<pre>    //Retrieve list of data values</pre>

<pre>    var list = series.getDataSet().getValues();</pre>

<pre>    var length = list.length;</pre>

<pre>    height = (length / 3 * 50) + 100;</pre>

<pre>    if (reportContext.getOutputFormat() != "html"){</pre>

<pre>      height = Math.min(height, 700); </pre>

<pre>    }           </pre>

<pre>    chart.getBlock().getBounds().setHeight(height);</pre>

<pre>  }</pre>

}

### Dynamically set the width of the chart based upon the width report parameter

<pre>function beforeGeneration( chart, icsc )</pre>

<pre>{</pre>

<pre>  var reportContext = icsc.getExternalContext().getScriptable();</pre>

    var width = reportContext.getParameterValue("width");       

<pre>  if(width != null) {</pre>

<pre>    chart.getBlock().getBounds().setWidth((width));          </pre>

<pre>  }      </pre>

<pre>} </pre>

### Dynamically set the color of a bar graph column based upon the selected report label

<pre>function beforeDrawDataPoint(dph, fill, icsc)</pre>

<pre>{</pre>

<pre>    var label = icsc.getExternalContext().getScriptable().getParameterValue("categoryLabel");</pre>

<pre>    var val = dph.getBaseDisplayValue();</pre>

<pre>    if (val == label){</pre>

<pre>        fill.set(255, 0, 0);</pre>

<pre>    }</pre>

<pre>}</pre>