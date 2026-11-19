# Enzos spel

Statiska webbläsarspel. `index.html` i roten är startsidan; varje spel ligger i
en egen mapp med egen `index.html` så att en ny release bara är en ny mapp.

Bygget sker hos agentbuild från `main` – varje push deployas automatiskt.
Containern körs som uid 10001 med read-only filarkiv och lyssnar på `$PORT`.