## [View a Recording in JFR Analytics](#view-a-recording-in-jfr-analytics)

Open an archived recording in **Flight Recorder → Analyze → Analytics** to inspect its events.
The **Queries** tab lets you write SQL with [`jfr-analytics`](https://github.com/moditect/jfr-analytics).
The Beta **Views** tab runs the JDK's built-in `jfr view` reports on the same recording.

{% include howto_step.html
  summary="Open an archived recording in Analytics"
  image-name="4.3.0/archives-actions-1.png"
  caption="In <i>Flight Recorder → Analyze → Archives</i>, open the recording's three-dot menu and
    select <i>View in Analytics ...</i>. Cryostat fills in the <i>JVM ID</i> and <i>Filename</i>.
    If you open <i>Analytics</i> directly, select the JVM ID first, then the filename."
%}

### [Run SQL queries](#run-sql-queries)

When an `Archived Recording` is loaded for analysis, **Cryostat** retains a local
copy of that data for some time to avoid re-loading the data from object storage
for each SQL query. This reduces the request latency of follow-up queries and may
reduce the operational costs of object storage requests and data transfers if
using external commercial object storage.

<ol>
  <li>
    {% include howto_step.html
      summary="Choose a sample query or enter your own query"
      image-name="4.3.0/view-in-analytics-1.png"
      caption="
        On the <i>Queries</i> tab, click <i>Insert sample query</i> or type SQL into the upper editor.
        Click the triangular <i>Execute query</i> button to see the result below.
      "
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Test the <code>'tables'</code> sample meta-query"
      image-name="4.3.0/view-in-analytics-2.png"
      caption="
        The first sample meta-query is simply 'tables'. This meta-query lists all of the
        tables present in the database view of the recording. Each Flight Recorder event
        type is represented as a table.
      "
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Test the <code>'columns $TABLE_NAME'</code> sample meta-query"
      image-name="4.3.0/view-in-analytics-3.png"
      caption="
        Replace <code>$TABLE_NAME</code> with an event type from the <code>tables</code> result.
        For example, <code>columns jdk.CPULoad</code> lists the fields you can query for CPU load events.
      "
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Compare JVM and machine CPU load"
      image-name="4.3.0/view-in-analytics-4.png"
      caption="
        Select the <i>CPU load statistics</i> sample and execute it. The six values are the
        minimum, maximum, and average JVM user CPU load, followed by the same three statistics
        for the whole machine.
      "
    %}
  </li>
</ol>

### [Run a built-in JFR view (Beta)](#run-a-built-in-jfr-view-beta)

In **Settings → Advanced**, set **Feature level** to **Beta**. Then open the archived recording
in **Analytics** and select **Views**. See [Configure Feature Level](#configure-feature-level).

<ol>
  <li>
    {% include howto_step.html
      summary="Check the recording's time span"
      image-name="4.3.0/jfr-view-recording.png"
      caption="Leave <i>View</i> set to <code>recording</code> and click the triangular <i>Render view</i> button.
        The <i>Recording Information</i> report shows the event count, the first and last recorded events,
        and the elapsed time between them. Check that this interval covers the period you want to investigate."
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Find a view for an allocation investigation"
      image-name="4.3.0/jfr-view-select.png"
      caption="Open the <i>View</i> menu to browse the JVM, Environment, and Application groups.
        To find the allocation reports, type <code>allocation</code> in <i>Filter views</i> and
        select <code>allocation-by-class</code> under <i>Application</i>."
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Read the allocation report"
      image-name="4.3.0/jfr-view-allocation-by-class.png"
      caption="Click <i>Render view</i> again. The <i>Allocation Pressure</i> column shows each object type's
        share of sampled allocation. Start with the types at the top of the table when investigating allocation
        pressure. The report needs allocation samples from the recording."
    %}
    <p>
      To adjust a table, set <i>Width</i> in characters, use <i>Cell height</i> to limit lines per cell,
      or use <i>Truncate</i> to choose which end of a long value to shorten. Turn on <i>Verbose</i> to
      include the query behind the view. Render again to apply the options, then use
      <i>Copy result to clipboard</i> to copy the text.
    </p>
  </li>
</ol>
