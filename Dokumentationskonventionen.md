**Die Dateien (in den Issues verlinkt) können direkt im Browser bearbeitet werden!**

**ACHTUNG!**
\SECH und \SEARCH bitte nicht in der Definition von einem label (also im \label-Kommando) verwenden

**ACHTUNG** Unterstriche müssen escaped werden! -> \_

**ACHTUNG!**
Anführungsstriche sind wie folgt zu schreiben:
- linker Anführungsstrich: \glqq Wort… (für left german doublequote)
- rechter Anführungsstrich: …Wort\grqq\xspace (für right german doublequote)

**edit**: da wir das Paket ngerman verwenden geht dies auch "einfacher" mit **"`**Wort**"'**

In der [Dokumentation](https://github.com/SECH-Tag-EEXCESS-Browser/SeCH/blob/dev-may/Dokumentation/Dokumentation.pdf) entsteht die Gliederung in Teile (\part).
Kapitel wurden mit \include eingebunden.

```latex
\part{Teil}  
\include{Kapitel-Datei}
```

In den eingebundenen Kapiteln-Dateien wurde untergliedert in:

```latex
%\part{Teil} // zur Orientierung in welchem Teil/Kapitel man sich befindet.
\chapter{Kapitel}  
\section{Abschnitt}  

% ab hier (spätestens ab \subsection) ist die Gliederung nur als inhaltlicher
% Anhaltspunkt gedacht, und es soll nicht beschreiben werden wie, sondern eher
% warum es die (untergeordnete) Komponente(n) gibt. 

\subsection{Teilabschnitt}  
\subsubsection{Unterteilabschnitt}

% Bis hier reicht die inhaltliche Gliederung, die folgenden Gliederungspunkte
% stehen, wenn erforderlich, zur weiteren Untergliederung zur Verfügung.
 
\paragraph{Paragraph}  
\subparagraph{Unterparagraph}
```

In den (bereits) inkludierten Kapitel-Dateien wurden weitere Abschnitts-Dateien eingebunden mit:

```latex
\input{Abschnitts-Datei}
```

Aufzählungen haben die Form:

```latex
\begin{enumerate}  
     \item Eine  
     \item kleine  
     \item Aufzählung  
\end{enumerate}
```

Listen haben die Form:

```latex
\begin{itemize}
     \item Eine  
     \item kleine  
     \item Liste  
\end{itemize}
```

Bilder werden eingefügt mit:

```latex
\includegraphics[height=0.1\textheight]{Bild.png}
% um relativ zur Textgröße zu sein
% oder
\includegraphics[width=2.5cm]{Bild.png}
% um eine bestimmte Breite zu haben
% oder
\includegraphics[scale=0.5]{Bild.png}
% um eine bestimmte Skalierung (in Bezug auf die Originalgröße) zu haben.
%
% es ist ausserdem noch möglich [height=\textheight] oder [width=\textwidth]
% zu verwenden. In Bezug auf Textbreite/-höhe auf der Seite.
```

Bitte verwendet Bildunterschriften, z.B. in der Form:

```latex
\begin{figure}[h]
	\centering
	\includegraphics[width=\textwidth]{Bild}
	\caption[Kurzeintrag]{Beschreibung}
\end{figure}
```

Bitte beachtet auch die Unterschiede zwischen den **vier**(von 5) verschiedenen Bindestrichen die LaTeX implementiert:

* -      => Bindestrich-Minus (ersetzt den Viertelgeviertstrich(das Divis),Bindestrich, Trennstrich)
* --     => Halbgeviertstrich (Gedankenstrich, Bis-Strich und Streckenstrich) z.B: Geldbeträge
* ---    => Geviertstrich (Spiegelstrich/Tabellenstrich) juristische Texte, im deutschen selten
* \minus => Minuszeichen

Um zusammengesetzte Worte bei Bedarf dynamisch trennen zu können benutzt man "=  
=> Trenn"=wort

Umbrüche:
Es gilt generell Umbrüche zu vermeiden. Wenn man einen Gedanken inhaltlich abgeschlossen hat macht man am besten einen Absatz. Möchte man doch umbrechen kann man folgende drei Möglichkeiten nutzen:

```latex
\linebreak[0-4] % vergleichbar
\pagebreak[0-4]
% beendet den Absatz und bricht die Zeile um, vergleichbar einer Leerzeile. Dies
% ist die zu bevorzugende Variante. Die Parameter 0 - 4 stehen aufsteigend für
% die "Dringlichkeit" genau hier einen Zeilenumbruch zu machen.

\clearpage
% beendet die aktuelle Seite und zeichnet alle Abbildungen bis hierher.

\newline % vergleichbar
\newpage
% bewirkt einen Zeilenumbruch innerhalb eines Abschnitts, das ist typographisch
% eigentlich nicht wünschenswert und sollte vermieden werden.

\\ % nicht wirklich definiert, macht etwas ähnliches, wie \newline wir aber an 
% verschiedenen Stellen unterschiedlich interpretiert. Sollte \nweline vorgezogen
% werden, wir vermeiden jedoch auch \\
```