*Purpose*

> As a user  I want to see a simple visual representation of the structure of the Trust, so that I can see how roles and departments fit together.

> As HR I want to be able to control some elements of the people directory via SelectHR, to avoid duplication and ensure changes are made instantly.

> As a user I want the staff directory and the org chats to be related so that I can see where people fit in.

> As a UX designer, I want to include org charts as web content (not standalone), so that users have a seamless browsing experience.

*Troubleshooting*

- zoom is limited
- org charts are prevented from being pushed off the screen
- HR updates org charts at 5am syncs imports Select HR data. Any users who have left will be disabled. 
- HR have the option to show and hide someone 
- In the HR data there are Departments and Divisions, a department eg. People and Facilities is a division
- Override / Administer Org chart settings / exceptions - this page HR can access, and it is up to them to own and manage. Extra org chart - you can add someone to an extra org chart goup but they have to have someone as their line manager to appear there. Extra manager - for someone who is in two teams 
- Secondments don’t show in org charts 
- On a profile - the way to indicate that you are on a secondment is in the status field. 
- **Shared PAs** aren't currently supported 
- **Grey lines** aren't currently supported 
- **Accents in Names** aren't currently supported [Here] is a doc with a conversation with HR about this (https://docs.google.com/document/d/1GkTqMLEZWzDMPYEBWtjR4Ey-ee_4XwiH8OeP2M0bZ_4/edit)
- People who are on **maternity leave** at the bottom left of the screen and their cover is in the org chart
- We don't show **interns** in the org charts 
- **Grads** Graudates - we have asked HR if they can include them in the org chart in the place they are doing their placement - this is yet to be confirmed 

Department name changes 
- When HR data updates, the change should pull through to the org chart and to profiles
- The link to the org chart in the department group will need to be changed


All the information for the org charts comes from Select HR. There are two extracts:
* OrgStructure.csv | Structure of the trust with team leaders.
* OrgPeopleData.csv | People data for the trust.

The aim of the PHP on the site is to output a json page which is then pulled in by the Javascript that Gareth has written. It should look similar to : 

    {"id":1,"title":"Wellcome Trust","root":{"id":"421","parent":"0","title":"Jeremy Farrar","profileUrl":"\/user\/farrarj","subtitle":"Director","children":[{"id":"423","parent":"421","title":"Collette Mitchell","subtitle":"PA to the Director","profileUrl":"\/user\/mitchelc","type":"staff"},{"id":"654","parent":"421","title":"Danny Truell","subtitle":"Chief Investment Officer","profileUrl":"\/user\/truelld","chartUrl":"\/organisation\/investments"},{"id":"21008","parent":"421","title":"Simon Chaplin","subtitle":"Director of Culture \u0026 Society","profileUrl":"\/user\/chaplins","chartUrl":"\/organisation\/culture-and-society"},{"id":"21014","parent":"421","title":"Kevin Moses","subtitle":"Director of Science","profileUrl":"\/user\/mosesk","chartUrl":"\/organisation\/science"},{"id":"21428","parent":"421","title":"Susan Wallcraft","subtitle":"General Counsel \u0026 Company Secretary","profileUrl":"\/user\/wallcras","chartUrl":"\/organisation\/legal"},{"id":"21911","parent":"421","title":"Clare Matterson","subtitle":"Director of Strategy","profileUrl":"\/user\/mattersc","chartUrl":"\/organisation\/strategy"},{"id":"21943","parent":"421","title":"Tim Livett","subtitle":"Chief Finance Officer","profileUrl":"\/user\/livettt","chartUrl":"\/organisation\/finance-and-it"},{"id":"21946","parent":"421","title":"Ted Smith","subtitle":"Director of People and Facilities","profileUrl":"\/user\/smitht","chartUrl":"\/organisation\/people-and-facilities"},{"id":"22346","parent":"421","title":"Philip Green","subtitle":"Head of Director\u0027s Office\/Head of Board Management and Coordination","profileUrl":"\/user\/greenp","chartUrl":"\/organisation\/directors-office"},{"id":"22356","parent":"421","title":"Steve Caddick","subtitle":"Director of Innovation","profileUrl":"\/user\/caddicks","chartUrl":"\/organisation\/innovations"}]}}

* title: Name of Department or name of person
* id: Users post id (select hr)
* parent: Users line managers post id (select hr)
* subtitle: Job title
* profileUrl: Url to profile
* chartUrl: Down link to chart if relevant
* upUrl: Up link to above chart if relevant
* staff: Make them go to the side (assistant)

The link to a json page is orgchart/json/{term_id}.

## Org chart logic

* The tree of the org chart is a taxonomy vocabulary called "Trust Stucture". This represents the entire hierarchical structure of the trust.
* All teams have a "team leader" which is designated in Select hr.
* For a team that is the base level of the org chart
  - All users who have the requisite team as their own team are selected for the org chart.
* For a Team that is above the base level of the org chart (therefore has a child)
  -  The team leader + all reportees of the team leader + people who have that org chart as their team are selected.
* The hierarchical tree is created using the post id (field_user_post_id) and report post id (field_user_report_post_id).
* If a user has been flagged as being an assistant (field_user_assistant) then the staff attribute is given).
* If a user has been flagged as being on mat leave are removed and displayed entirely separately.
* Vacancies are stored in a separate table and added based on post_id and report_post_id before rendering.

## Overrides

There are two possible org chart overrides. These can be administered at 'intranet-administration/org-chart-settings'.

1. A user can be added to a new team which is not their own. They will only display if their line manager is also in the team they are added to.
2. A user can be given a new line manager. This means that they will display in a team where the line manager is used to choose who is in the chart (ie. when it's not the bottom rung).

The overrides can be used in tandem to display anybody.