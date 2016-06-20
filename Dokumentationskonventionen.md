In der **Dokumentation.tex** entsteht die Gliederung in Teile (\part) und Dateien werden mit \include eingebunden.

```latex
\part{Teil}  
\include{Datei}
```

In den eingebundenen Dateien wird untergliedert in:

```latex
\chapter{Kapitel}  
\section{Abschnitt}  

% ab hier (spätestens ab \subsection) ist die Gliederung nur als inhaltlicher
% Anhaltspunkt gedacht, und es soll nicht beschreiben werden was, sondern eher
% warum es die übergeordnete Komponente gibt. 

\subsection{Teilabschnitt}  
\subsubsection{Unterteilabschnitt}

% Bis hier reicht die inhaltliche Gliederung, die folgenden Gliederungspunkte
% stehen, wenn erforderlich, zur weiteren Untergliederung zur Verfügung.
 
\paragraph{Paragraph}  
\subparagraph{Unterparagraph}
```

In den (bereits) inkludierten Dateien können weitere (Unter-)Dateien eingebunden werden mit:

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