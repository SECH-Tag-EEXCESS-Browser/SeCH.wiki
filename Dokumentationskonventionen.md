In der [Dokumentation](https://github.com/SECH-Tag-EEXCESS-Browser/SeCH/blob/dev-may/Dokumentation/Dokumentation.pdf) entsteht die Gliederung in Teile (\part).
Kapitel wurden mit \include eingebunden.

```latex
\part{Teil}  
\include{Datei}
```

In den eingebundenen Kapiteln wurde untergliedert in:

```latex
%\part{Teil} // zur Orientierung in welchem Dokument-Teil/-Kapitel man sich befindet.
\chapter{Kapitel}  
\section{Abschnitt}  

% ab hier (spätestens ab \subsection) ist die Gliederung nur als inhaltlicher
% Anhaltspunkt gedacht, und es soll nicht beschreiben werden wie, sondern eher
% warum es die (untergeordnete) Komponente gibt. 

\subsection{Teilabschnitt}  
\subsubsection{Unterteilabschnitt}

% Bis hier reicht die inhaltliche Gliederung, die folgenden Gliederungspunkte
% stehen, wenn erforderlich, zur weiteren Untergliederung zur Verfügung.
 
\paragraph{Paragraph}  
\subparagraph{Unterparagraph}
```

In den (bereits) inkludierten Dateien wurden weitere (Unter-)Dateien eingebunden mit:

```latex
\input{(Unter-)Datei}
```

Aufzählungen haben die Form:

```latex
\begin{enumerate}  
     \item Eine  
     \item kleine  
     \item Aufzählung  
\end{enumerate}
```