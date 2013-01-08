`

	{
	app: 'Todo'
	description: 'My todos',
	creator: 1,
	createDate: 'yyyy-mm-dd',
	forms: [
			{
				id: 1
				label: 'Add a todo',
				groups: [1],
				controls: ['submit', 'reset'],
				layout: '<form method="{action}">
					<div class="row-fluid">
						<div class="span6">{tasks.name}</div>
						<div class="span6">{tasks.createdate}</div>
					</div>
					{button.submit}
					{button.reset}
					</form>'
			}
		],
	groups: [
			{
				id: 1,
				name: 'tasks',
				label: 'Tasks',
				repeat: false,
				repeats: [min, max]
			}
		],
	elements: [
			{
				id: 1,
				label: 'Task name',
				name 'name',
				plugin : {type: 'field', length: 20, password: true, placeholder: 'Enter a task'},
				group: 1,
				tip: 'tip text'
			},
			{
				id: 2,
				label: 'Create date',
				name: 'createdate',
				plugin : {type: 'date', length: 10, password: true, placeholder: 'Enter a task'},
				group: 1,
				tip: ''
			},
		]
	}

`
