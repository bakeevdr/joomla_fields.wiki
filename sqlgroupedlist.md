```xml
<field
	name="base"
	type="SQLGroupedList"
	default=""
	label="База"
	query="SELECT fl.id, fl.name, fr.title FROM #__visforms fr inner join #__visfields fl on fl.fid=fr.id; "
	field_key="id"
	field_value="name"
	field_group='title'>
	<option
			value=""
			disabled='true'>--== Select data ==--</option>
	<group
			label="Group 1"
			query="SELECT id, name as text FROM #__visfields"
			field_key="id"
			field_value="text">
		<option value="xxx"></option>
	</group>
	<group
		label="Group 2"
		query="SELECT id, name as text FROM #__visfields"
		field_key="id"
		field_value="text" />
</field>
```