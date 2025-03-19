<form version="1.1">
  <label>AKS Cluster DBT Logs-XML</label>
  <description>Dashboard to monitor pod logs in a specific namespace with time filters.</description>
  <!-- Fieldset for Input Filters -->
  <!-- Pod Logs Chart -->
  <fieldset>
    <input type="dropdown" token="aks_namespace">
      <label>Select Namespace</label>
      <search>
        <query>index=d2s | dedup namespace | table namespace</query>
      </search>
      <fieldForValue>namespace</fieldForValue>
      <fieldForLabel>namespace</fieldForLabel>
      <query>index=d2s | dedup namespace | table namespace</query>
      <default>*</default>
    </input>
    <input type="dropdown" token="aks_pod_name">
      <label>Select Pod</label>
      <search>
        <query>index=d2s namespace=$aks_namespace$ | dedup pod_name | table pod_name</query>
      </search>
      <fieldForValue>pod_name</fieldForValue>
      <fieldForLabel>pod_name</fieldForLabel>
      <query>index=d2s namespace=$aks_namespace$ | dedup pod_name | table pod_name</query>
      <default>*</default>
    </input>
    <input type="time" token="time_range">
      <default>
        <earliest>-24h@h</earliest>
        <latest>now</latest>
      </default>
    </input>
  </fieldset>
  <row>
    <panel>
      <title>Pod Logs</title>
      <table>
        <search>
          <query>index=d2s namespace=$aks_namespace$ pod_name=$aks_pod_name$</query>
          <earliest>$time_range.earliest$</earliest>
          <latest>$time_range.latest$</latest>
        </search>
        <option name="count">50</option>
      </table>
    </panel>
  </row>
</form>