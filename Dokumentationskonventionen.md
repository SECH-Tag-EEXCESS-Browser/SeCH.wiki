Die **Ordnerstruktur** im Ordner Documentation orientiert sich an der **Gliederung**.

In der **Dokumentation.tex** entsteht die Gliederung in Teile (\part) und Dateien werden mit \include eingebunden.

```latex
\part{Teil}  
\include{Datei}
```

In den eingebundenen Dateien wird untergliedert in:

```latex
\chapter{Kapitel}  
\section{Abschnitt}  
\subsection{Teilabschnitt}  
\subsubsection{Unterteilabschnitt}

% ab hier nur als inhaltlicher Anhaltspunkt, nicht beschreiben was,
% eher beschreiben, warum es die übergeordnete Komponente gibt.  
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