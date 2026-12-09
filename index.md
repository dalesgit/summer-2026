![[assets/bishops-province8-mokuleia-full-moon.jpg]]

```dataview
TABLE dateformat(file.mtime, "dd.MM.yyyy HH:mm") AS "Last created"
FROM ""
SORT file.ctime DESC
LIMIT 25   
```

${query[[from p = index.tag "page" 
where p.created:startsWith("2026") 
order by p.created desc limit 15
select templates.pageItem(p)
]]}

[Hannah Arendt](<A Dense Life of Hannah Arendt Doesn’t Justify Its Prodigious Research.md>)


# Recent quick notes
${widgets.commandButton("Create quick note", "Quick Note")}

${some(query[[
  from p = index.subPages("Inbox")
  order by p.lastModified desc
  limit 10 select templates.fullPageItem(p)
]]) or "_No quick notes yet!_"}

# Recent journal entries
${widgets.commandButton("Today's entry", "Journal: Today")}

${some(query[[
  from j = index.pages(config.get("journal.tag"))
  where j.tag == "page"
  order by j.date desc
  limit 14
  select templates.pageItem(j)
]]) or "_No journal entries yet!_"}

# Recent incomplete tasks
${some(query[[
  from t = index.tasks()
  where not t.done
  order by t.pageLastModified
  desc limit 25
  select templates.taskItem(t)
]]) or "_All tasks done!_"}

# Recently modified pages
${query[[
  from p = index.contentPages()
  order by p.lastModified desc
  limit 10
  select templates.fullPageItem(p) 
]]}
