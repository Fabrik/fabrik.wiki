`

	{
		app: 'Todo'
		description: 'My todos',
		creator: 1,
		createDate: 'yyyy-mm-dd',
		lists: [{
			id: 1,
			label: 'Outstanding Tasks',
			order: [{element: 1, direction: 'desc', default: true}]
			columns: [{element: 2, label: 'date', filter: {type: field}, {element: 1, label: ''}],
			layout: '<table>
						<thead>
							<tr>
								<th>{{tasks.name.label}}</th>
								<th>{{tasks.createdate.label}}</th>
							</tr>
						</thead>
						<tbody>
						{{#each rows}}
							<tr>
								<td>{{this.name}}</td>
								<td>{{this.createdate}}</td>
							</tr>
						{{/each}}
					</table>'
			form: {
					id: 1
					label: 'Test form',
					groups: [1],
					controls: ['submit', 'reset'],
					layout: '<form method="{action}">
						<fieldset data-group="{group.1.id}">
							<!-- elements should be restricted to be inside their groups field set -->
							<legend>{groups.1.label}</legend>
							<div class="row-fluid">
								<div class="span6">
									<label>{{task.name.label}} {{tasks.name.field}}</label>
								</div>
								<div class="span6">
									<label>{{tasks.createdate.label}} {{tasks.createdate.field}}</label>
								</div>
							</div>
						</fieldset>

						{{controls.submit}}
						{{controls.reset}}
						</form>'
				}
		}]
	}

	// Groups & elements are not in apps - so they can be reused in multiple apps.
	
	groups: [
			{
				id: 1,
				creator: 1,
				name: 'tasks',
				label: 'Tasks',
				repeat: false,
				repeats: [min, max]
				elements: [1, 2]
			}
		],
	elements: [
			{
				id: 1,
				creator: 1,
				label: 'Task name',
				field: '<input type="text" length="20" placeholder="Enter a task" />',
				name 'name',
				plugin : {type: 'field', length: 20, password: false, placeholder: 'Enter a task'},
				group: 1,
				tip: 'tip text'
			},
			{
				id: 2,
				creator: 1,
				label: 'Create date',
				name: 'createdate',
				field: '<input type="date" length="10" />',
				plugin : {type: 'date', length: 10,
				group: 1,
				tip: '',
				validations: [{type: 'notempty', msg: 'please enter a create date}]
			},
		]
		
`