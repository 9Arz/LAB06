1. In one sentence: What does res.render(view, data) do?
=> It renders the specified EJS view template and injects the given data object for use in the template.

2. What is the difference between <%= %> and <%- %>?
=> <%= %> escapes HTML in the output (for safety), but <%- %> outputs unescaped/raw HTML.

3. Where does Express look for EJS templates (folder path)?
=> By default, Express looks in the 'views/' folder at the root of the project.