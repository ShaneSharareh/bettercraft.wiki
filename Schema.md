% Please add the following required packages to your document preamble:
% \usepackage[table,xcdraw]{xcolor}
% If you use beamer only pass "xcolor=table" option, i.e. \documentclass[xcolor=table]{beamer}
\begin{table}[]
\begin{tabular}{lll}
\cellcolor[HTML]{FFF}{\color[HTML]{24292E} \textbf{column name}} & data type & details                   \\
id                                                               & integer   & not null, primary key     \\
email                                                            & string    & not null, indexed, unique          \\
username                                                         & string    & not null, indexed, unique \\
password\_digest                                                 & string    & not null                  \\
session\_token                                                   & string    & not null, indexed, unique \\
created\_at                                                      & datetime  & not null                  \\
updated\_at                                                      & datetime  & not null                 
\end{tabular}
\end{table}

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

