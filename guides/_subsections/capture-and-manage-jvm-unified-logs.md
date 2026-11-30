## [Capture and Manage JVM Unified Logs (Beta)](#capture-and-manage-jvm-unified-logs-beta)

Use JVM unified logging to investigate an issue such as long garbage collection pauses.
The Cryostat Agent can change what a running JVM logs and copy its log files into Cryostat for later analysis.

<ol>
  <li>
    In <i>Settings → Advanced</i>, set <i>Feature level</i> to <i>Beta</i>.
    Open <i>Diagnostics → Capture</i> and select the application's Cryostat Agent target.
    If the application appears twice, select its HTTP or HTTPS Agent connection.
    See <a href="#configure-feature-level">Configure Feature Level</a> for the setting and
    <a href="/docs/#using-the-cryostat-agent">Using the Cryostat Agent</a> for Agent setup.
  </li>
  <li>
    {% include howto_step.html
      summary="Choose what the JVM logs"
      image-name="4.3.0/unified-logging-configure.png"
      caption="On the <i>Garbage Collection and Logging</i> card, click <i>Enable</i>.
        Under <i>What to log</i>, move the JVM tags you want to <i>Chosen options</i>.
        Under <i>Decorators</i>, choose the fields to include on each line.
        For a GC investigation, the defaults select <code>gc</code> with <code>time</code> and <code>level</code>.
        Click <i>Enable</i> to apply."
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Check the status and log file path"
      image-name="4.3.0/unified-logging-status.png"
      caption="The card shows <i>Enabled</i>, the log file path on the target, the active tags, and the decorators.
        If logging is already enabled, click <i>Reconfigure</i> to change these settings.
        To stop logging, turn off the <i>Unified Logging</i> switch in that dialog and click <i>Save</i>."
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Pull the log into Unified Log Archives"
      image-name="4.3.0/unified-logging-pull.png"
      caption="After the JVM has written log entries, open <i>Diagnostics → Analyze → Unified Log Archives</i>
        with the same target selected. Click the <i>Pull log from Agent</i> toolbar icon.
        Each pull that returns data adds a separate file to the table. If Cryostat reports
        <i>No Unified Log Content</i>, wait for matching JVM activity and pull again.
        If the status card shows <code>/dev/stdout</code> or <code>/dev/stderr</code>, use
        <i>Reconfigure</i> on the Capture page and check that <i>Log File Path</i> points to a file."
    %}
  </li>
  <li>
    {% include howto_step.html
      summary="Label, download, or delete archived logs"
      image-name="4.3.0/unified-logging-manage.png"
      caption="Select one or more rows and click <i>Edit Labels</i>. Add a <code>key=value</code> label,
        such as <code>incident=gc-pause</code>, then click <i>Save</i>. To download one file,
        open its three-dot menu and choose <i>Download</i>. To remove archived copies, select their
        checkboxes, click <i>Delete</i>, and confirm if prompted. The target keeps its logging configuration."
    %}
  </li>
</ol>
