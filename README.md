

import React, { useEffect, useMemo, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import {
  AlarmClock, BarChart3, BookOpen, Brain, Calculator, CheckCircle2,
  ChevronRight, CircleHelp, ClipboardCheck, Flame, GraduationCap,
  Home, Layers3, Plus, RotateCcw, Search, Sparkles, Target, Trash2,
  Trophy, XCircle
} from "lucide-react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

const extraCards = [
  // Investition & Finanzierung: Grundlagen und statische Verfahren
  [1001,"Investition & Finanzierung","Basis","Welche Hauptbereiche umfasst die betriebliche Finanzwirtschaft?","Investition, Finanzierung und Finanzdisposition; im Zentrum stehen Planung, Steuerung und Kontrolle von Zahlungsströmen."],
  [1002,"Investition & Finanzierung","Basis","Welche Funktionen erfüllt Geld?","Tausch- und Zahlungsmittel, Recheneinheit und Wertaufbewahrungsmittel."],
  [1003,"Investition & Finanzierung","Basis","Was ist eine Investition aus zahlungsorientierter Sicht?","Eine heutige Auszahlung in der Erwartung künftiger Einzahlungen bzw. Rückflüsse."],
  [1004,"Investition & Finanzierung","Basis","Welche Investitionsarten werden unterschieden?","Sachinvestitionen, immaterielle Investitionen und Finanzinvestitionen."],
  [1005,"Investition & Finanzierung","Basis","Welche Phasen hat der Investitionsprozess?","Ziel- und Problemanalyse, Alternativensuche, Bewertung und Entscheidung, Realisation sowie Kontrolle."],
  [1006,"Investition & Finanzierung","Basis","Absolute und relative Vorteilhaftigkeit: Unterschied?","Absolut: Investition gegen Nullalternative. Relativ: Auswahl der besten von mehreren Alternativen."],
  [1007,"Investition & Finanzierung","Basis","Welche Ziele verfolgt die Finanzwirtschaft?","Rentabilität, Liquidität, Sicherheit und Unabhängigkeit. Liquidität ist eine zwingende Nebenbedingung."],
  [1008,"Investition & Finanzierung","Basis","Was kennzeichnet statische Investitionsrechnungen?","Durchschnitts- bzw. Einperiodenbetrachtung; Zahlungszeitpunkte und Zinseszins werden weitgehend vernachlässigt."],
  [1009,"Investition & Finanzierung","Basis","Wann eignet sich die Kostenvergleichsrechnung?","Bei Alternativen mit gleichen Leistungen bzw. Erlösen; gewählt wird die kostengünstigste Alternative."],
  [1010,"Investition & Finanzierung","Mittel","Wann sind Stückkosten statt Gesamtkosten zu vergleichen?","Wenn sich die Ausbringungsmengen der Alternativen unterscheiden."],
  [1011,"Investition & Finanzierung","Mittel","Was sind Sunk Costs?","Bereits angefallene, nicht mehr beeinflussbare Kosten; sie sind für die Entscheidung irrelevant."],
  [1012,"Investition & Finanzierung","Mittel","Wie lautet die Formel für kalkulatorische Abschreibung?","(Anschaffungswert minus Liquidationserlös) geteilt durch Nutzungsdauer."],
  [1013,"Investition & Finanzierung","Mittel","Wie berechnet sich die durchschnittliche Kapitalbindung?","Bei linearem Kapitalabbau: (Anschaffungswert plus Liquidationserlös) geteilt durch 2."],
  [1014,"Investition & Finanzierung","Mittel","Wie berechnen sich kalkulatorische Zinsen?","Durchschnittliche Kapitalbindung mal Kalkulationszinssatz."],
  [1015,"Investition & Finanzierung","Mittel","Wie wird die kritische Menge zweier Anlagen bestimmt?","Kostenfunktionen Kfix + kvar × x gleichsetzen und nach x auflösen."],
  [1016,"Investition & Finanzierung","Schwer","Warum kann die Kostenvergleichsrechnung keine absolute Vorteilhaftigkeit beurteilen?","Weil sie die Erlösseite und den Vergleich mit der Nullalternative nicht vollständig berücksichtigt."],
  [1017,"Investition & Finanzierung","Basis","Gewinnvergleichsrechnung: Entscheidungsregel?","Gewinn = Erlöse minus Kosten; relativ maximalen Gewinn wählen, absolut muss der Gewinn positiv sein."],
  [1018,"Investition & Finanzierung","Mittel","Wie lautet die Break-even-Formel?","Fixkosten geteilt durch Preis minus variable Stückkosten."],
  [1019,"Investition & Finanzierung","Mittel","Wie lautet die Nettorentabilität?","Kalkulatorischer Gewinn geteilt durch durchschnittliche Kapitalbindung mal 100."],
  [1020,"Investition & Finanzierung","Mittel","Wie lautet die Bruttorentabilität?","(Gewinn plus kalkulatorische Zinsen) geteilt durch durchschnittliche Kapitalbindung mal 100."],
  [1021,"Investition & Finanzierung","Mittel","Wie funktioniert die Kumulationsmethode der Amortisation?","Jährliche tatsächliche Rückflüsse werden addiert, bis die Anfangsauszahlung gedeckt ist."],
  [1022,"Investition & Finanzierung","Schwer","Welche Schwäche hat die statische Amortisationsrechnung?","Zahlungen nach dem Amortisationszeitpunkt und der Zeitwert des Geldes werden nicht angemessen berücksichtigt."],
  // Dynamische Verfahren und Steuern
  [1023,"Investition & Finanzierung","Basis","Was ist die Grundidee dynamischer Investitionsrechnung?","Zahlungen verschiedener Zeitpunkte werden durch Auf- oder Abzinsung vergleichbar gemacht."],
  [1024,"Investition & Finanzierung","Basis","Aufzinsungs- und Abzinsungsfaktor?","Aufzinsung: (1+i)^t. Abzinsung: 1/(1+i)^t."],
  [1025,"Investition & Finanzierung","Mittel","Was ist der Rentenbarwertfaktor?","Er ermittelt den Barwert einer konstanten nachschüssigen Rente über mehrere Perioden."],
  [1026,"Investition & Finanzierung","Mittel","Was ist der Annuitätenfaktor?","Kehrwert des Rentenbarwertfaktors; er wandelt einen Barwert in eine konstante Jahreszahlung um."],
  [1027,"Investition & Finanzierung","Mittel","Wie lautet der Barwert einer ewigen Rente?","Konstante jährliche Rente geteilt durch Zinssatz i."],
  [1028,"Investition & Finanzierung","Mittel","Wie interpretierst du einen positiven Kapitalwert?","Vermögenszuwachs gegenüber einer Alternativanlage zum Kalkulationszins."],
  [1029,"Investition & Finanzierung","Mittel","Wie wird ein Liquidationserlös im Kapitalwert erfasst?","Als zusätzliche Einzahlung am Nutzungsende, abgezinst auf t=0."],
  [1030,"Investition & Finanzierung","Basis","Was macht die Annuitätenmethode?","Sie transformiert den Kapitalwert in eine äquivalente konstante jährliche Zahlung."],
  [1031,"Investition & Finanzierung","Schwer","Warum ist die Annuitätenmethode bei unterschiedlichen Nutzungsdauern heikel?","Sie kann unterschiedliche Wiederanlageannahmen enthalten; ein gemeinsamer Planungszeitraum ist nötig."],
  [1032,"Investition & Finanzierung","Schwer","Warum können Kapitalwert und interner Zinsfuß unterschiedliche Rangfolgen liefern?","Kapitalwert unterstellt Wiederanlage zum Kalkulationszins, IRR zum internen Zinsfuß."],
  [1033,"Investition & Finanzierung","Schwer","Wie wird der interne Zinsfuß linear interpoliert?","Zwei Versuchszinsen mit positivem und negativem Kapitalwert bestimmen und die Nullstelle dazwischen annähern."],
  [1034,"Investition & Finanzierung","Schwer","Wann kann es mehrere interne Zinsfüße geben?","Bei Zahlungsreihen mit mehreren Vorzeichenwechseln."],
  [1035,"Investition & Finanzierung","Basis","Was misst die Vermögensendwertmethode?","Den Vermögenszuwachs am Ende des Planungszeitraums nach Aufzinsung aller Zahlungen."],
  [1036,"Investition & Finanzierung","Mittel","Welchen Vorteil hat die Vermögensendwertmethode?","Unterschiedliche Soll- und Habenzinsen können berücksichtigt werden."],
  [1037,"Investition & Finanzierung","Schwer","Optimale Nutzungsdauer bei einmaliger Investition?","Kapitalwerte für alle möglichen Nutzungsdauern inklusive Liquidationserlös berechnen; Maximum wählen."],
  [1038,"Investition & Finanzierung","Schwer","Optimale Nutzungsdauer bei unendlicher Wiederholung?","Kapitalwerte in Annuitäten transformieren; höchste Annuität wählen."],
  [1039,"Investition & Finanzierung","Mittel","Wie lautet die Gewinnsteuer-Bemessungsgrundlage im Standardmodell?","Einzahlungen minus Auszahlungen minus steuerliche Abschreibung."],
  [1040,"Investition & Finanzierung","Mittel","Wie lautet der Nachsteuer-Kalkulationszins vereinfacht?","i nach Steuern = i × (1 minus Steuersatz)."],
  [1041,"Investition & Finanzierung","Mittel","Warum erhöht frühe steuerliche Abschreibung häufig den Kapitalwert?","Steuerentlastungen erfolgen früher; spätere Steuerzahlungen werden stärker abgezinst."],
  // Finanzierung
  [1042,"Investition & Finanzierung","Basis","Nach welchen Kriterien werden Finanzierungsformen geordnet?","Mittelherkunft, Rechtsstellung, Dauer der Kapitalüberlassung und Finanzierungsanlass."],
  [1043,"Investition & Finanzierung","Basis","Ordne Selbst-, Rückstellungs-, Beteiligungs- und Kreditfinanzierung ein.","Selbst: innen/eigen. Rückstellung: innen/fremd. Beteiligung: außen/eigen. Kredit: außen/fremd."],
  [1044,"Investition & Finanzierung","Basis","Was ist stille Selbstfinanzierung?","Einbehalt nicht ausgewiesener Gewinne durch Bildung stiller Reserven."],
  [1045,"Investition & Finanzierung","Basis","Was ist der Kapitalfreisetzungseffekt aus Abschreibungen?","Verdiente Abschreibungsgegenwerte stehen bis zur Ersatzinvestition als liquide Mittel bereit."],
  [1046,"Investition & Finanzierung","Mittel","Welche Annahmen braucht der Lohmann-Ruchti-Effekt?","Gleichartige Anlagen, konstante Preise, sofortige Reinvestition, ausreichender Absatz und vereinfachend keine Zinseffekte."],
  [1047,"Investition & Finanzierung","Basis","Warum finanzieren Rückstellungen das Unternehmen?","Aufwand fällt vor Auszahlung an; die zwischenzeitlich verfügbaren Mittel können genutzt werden."],
  [1048,"Investition & Finanzierung","Basis","Was ist Finanzierung aus Vermögensumschichtung?","Gebundenes Vermögen wird verkauft und in liquide Mittel umgewandelt, etwa nicht betriebsnotwendige Grundstücke."],
  [1049,"Investition & Finanzierung","Basis","Was ist Factoring?","Laufender Verkauf kurzfristiger Forderungen aus Lieferungen und Leistungen an einen Factor."],
  [1050,"Investition & Finanzierung","Basis","Echtes und unechtes Factoring?","Echt: Ausfallrisiko geht auf Factor über. Unecht: Ausfallrisiko bleibt beim Verkäufer."],
  [1051,"Investition & Finanzierung","Basis","Offenes und stilles Factoring?","Offen: Kunde kennt Forderungsverkauf. Still: Kunde wird nicht informiert."],
  [1052,"Investition & Finanzierung","Mittel","Welche Funktionen kann Factoring übernehmen?","Finanzierung, Debitoren-/Inkassoservice und Delkrederefunktion."],
  [1053,"Investition & Finanzierung","Basis","Factoring und Forfaitierung: Unterschied?","Factoring betrifft laufend kurzfristige Forderungen; Forfaitierung regresslos einzelne meist langfristige Exportforderungen."],
  [1054,"Investition & Finanzierung","Basis","Was bedeuten Bonität und Rating?","Bonität ist Kreditwürdigkeit; Rating ist die systematische Bewertung des Ausfallrisikos."],
  [1055,"Investition & Finanzierung","Mittel","Bürgschaft und Garantie: Unterschied?","Bürgschaft ist akzessorisch zur Hauptschuld; Garantie ist ein eigenständiges Versprechen."],
  [1056,"Investition & Finanzierung","Basis","Was ist ein Kontokorrentkredit?","Flexible kurzfristige Bankfinanzierung über eine Kreditlinie auf laufendem Konto."],
  [1057,"Investition & Finanzierung","Mittel","Wie lautet die Effektivzinsformel des Lieferantenkredits?","Skonto/(100-Skonto) × 360/(Zahlungsziel-Skontofrist) × 100."],
  [1058,"Investition & Finanzierung","Basis","Was ist ein Schuldscheindarlehen?","Mittel- bis langfristiges Großdarlehen im Private Placement; der Schuldschein ist kein Wertpapier."],
  [1059,"Investition & Finanzierung","Basis","Was ist eine Anleihe?","Verbrieftes Schuldversprechen mit Zins- und Rückzahlungsanspruch."],
  [1060,"Investition & Finanzierung","Mittel","Was sind Stückzinsen?","Seit dem letzten Kupontermin bis zum Kaufzeitpunkt aufgelaufene anteilige Zinsen."],
  [1061,"Investition & Finanzierung","Basis","Was ist ein Zero Bond?","Anleihe ohne laufende Kupons; Rendite entsteht aus Ausgabeabschlag und Rückzahlung."],
  [1062,"Investition & Finanzierung","Basis","Welche Rechte verbrieft eine Aktie?","Vermögensrechte wie Dividende und Bezugsrecht sowie Verwaltungsrechte wie Stimm- und Auskunftsrecht."],
  [1063,"Investition & Finanzierung","Basis","Inhaber-, Namens- und vinkulierte Namensaktie?","Inhaber: Übertragung durch Besitzwechsel. Name: Aktienregister. Vinkuliert: Zustimmung der Gesellschaft nötig."],
  [1064,"Investition & Finanzierung","Basis","Nennwert- und Stückaktie?","Nennwertaktie lautet auf Geldbetrag; Stückaktie repräsentiert einen rechnerischen Kapitalanteil."],
  [1065,"Investition & Finanzierung","Mittel","Welche Kapitalerhöhungsformen gibt es?","Ordentliche, bedingte, genehmigte Kapitalerhöhung und Kapitalerhöhung aus Gesellschaftsmitteln."],
  [1066,"Investition & Finanzierung","Mittel","Wie wirkt eine Barkapitalerhöhung bilanziell?","Liquidität steigt; Nennbetrag erhöht gezeichnetes Kapital, Agio erhöht Kapitalrücklage."],
  // Rechnungslegung: Grundlagen und GoB
  [2001,"Rechnungslegung","Basis","Wer ist nach HGB grundsätzlich buchführungspflichtig?","Alle Kaufleute nach § 238 Abs. 1 HGB."],
  [2002,"Rechnungslegung","Basis","Was ist ein Istkaufmann?","Wer ein Handelsgewerbe betreibt; die Registereintragung ist nur deklaratorisch."],
  [2003,"Rechnungslegung","Basis","Was ist ein Kannkaufmann?","Ein Kleingewerbetreibender, der durch freiwillige Registereintragung konstitutiv Kaufmann wird."],
  [2004,"Rechnungslegung","Basis","Was ist ein Formkaufmann?","Insbesondere GmbH, AG, KGaA und SE sind kraft Rechtsform Kaufleute."],
  [2005,"Rechnungslegung","Mittel","Fiktivkaufmann und Scheinkaufmann: Unterschied?","Fiktivkaufmann ist zu Unrecht eingetragen; Scheinkaufmann muss sich wegen zurechenbaren Rechtsscheins behandeln lassen."],
  [2006,"Rechnungslegung","Mittel","Welche Faktoren sprechen für ein Handelsgewerbe?","Umsatz, Vermögen, Beschäftigte sowie Vielfalt, Kunden-/Lieferantennetz, Kredite, Werbung, Lager und Internationalität."],
  [2007,"Rechnungslegung","Basis","Welche Schwellenwerte nennt § 241a HGB?","Für Einzelkaufleute höchstens 800.000 € Umsatz und 80.000 € Jahresüberschuss an zwei aufeinanderfolgenden Stichtagen."],
  [2008,"Rechnungslegung","Basis","Woraus besteht der Jahresabschluss eines Kaufmanns?","Bilanz und GuV; Kapitalgesellschaften ergänzen einen Anhang, ab mittelgroß grundsätzlich auch Lagebericht."],
  [2009,"Rechnungslegung","Mittel","Zahlungsmittelbestand, Geldvermögen und Reinvermögen?","Zahlungsmittel = Kasse + Sichtguthaben; Geldvermögen = Zahlungsmittel + Forderungen - Geldschulden; Reinvermögen ergänzt Sachwerte."],
  [2010,"Rechnungslegung","Mittel","Einzahlung, Einnahme und Ertrag unterscheiden.","Einzahlung verändert Zahlungsmittel, Einnahme Geldvermögen, Ertrag Reinvermögen/Eigenkapital ohne Einlage."],
  [2011,"Rechnungslegung","Mittel","Auszahlung, Ausgabe und Aufwand unterscheiden.","Auszahlung verändert Zahlungsmittel, Ausgabe Geldvermögen, Aufwand Reinvermögen/Eigenkapital ohne Entnahme."],
  [2012,"Rechnungslegung","Mittel","Was besagt das Kongruenzprinzip?","Alle Vermögensänderungen außer Einlagen und Entnahmen sollen grundsätzlich erfolgswirksam erfasst werden."],
  [2013,"Rechnungslegung","Mittel","Was bedeutet Pagatorik?","Aufwand und Ertrag müssen zahlungsabhängig sein; kalkulatorische Kosten gehören nicht in die HGB-GuV."],
  [2014,"Rechnungslegung","Mittel","Was bedeutet Zweischneidigkeit der Bilanz?","Bewertungsbedingte Erfolgsverschiebungen kehren sich in späteren Perioden grundsätzlich um."],
  [2015,"Rechnungslegung","Basis","Welche Hauptzwecke verfolgt HGB-Rechnungslegung?","Rechenschaft und Dokumentation, Ausschüttungs-/Zahlungsbemessung und Information."],
  [2016,"Rechnungslegung","Basis","Was besagt das Vorsichtsprinzip?","Risiken und Verluste vorsichtig berücksichtigen, unrealisierte Gewinne nicht vorwegnehmen; keine willkürliche Unterbewertung."],
  [2017,"Rechnungslegung","Mittel","Wann ist Gewinn nach dem Realisationsprinzip realisiert?","Regelmäßig bei Leistungserbringung, sicherem Gegenleistungsanspruch und Übergang der Preisgefahr."],
  [2018,"Rechnungslegung","Mittel","Was ist das Alimentationsprinzip?","Aufwendungen werden den Erträgen zugeordnet, die sie ermöglichen."],
  [2019,"Rechnungslegung","Mittel","Wie behandelt HGB langfristige Fertigung?","Grundsätzlich Completed Contract; Teilgewinn nur bei objektiv abgrenzbaren vertraglichen Teilabnahmen."],
  [2020,"Rechnungslegung","Mittel","Welche Folgen hat das Imparitätsprinzip?","Drohverlustrückstellungen, Niederstwertprinzip bei Aktiva und Höchstwertprinzip bei Schulden."],
  [2021,"Rechnungslegung","Basis","Was besagt der Vollständigkeitsgrundsatz?","Alle Vermögensgegenstände, Schulden, RAP, Aufwendungen und Erträge sind grundsätzlich vollständig zu erfassen."],
  [2022,"Rechnungslegung","Basis","Was besagt das Verrechnungsverbot?","Aktiva und Passiva sowie Aufwendungen und Erträge dürfen grundsätzlich nicht saldiert werden."],
  [2023,"Rechnungslegung","Mittel","Going Concern: Prognosezeitraum?","Mindestens zwölf Monate nach dem Abschlussstichtag."],
  [2024,"Rechnungslegung","Basis","Was fordert die Einzelbewertung?","Jeder Vermögensgegenstand und jede Schuld ist grundsätzlich einzeln zu bewerten."],
  [2025,"Rechnungslegung","Mittel","Welche Ausnahmen von Einzelbewertung gibt es?","Bewertungseinheiten, Festwert, Gruppenbewertung und Verbrauchsfolgeverfahren wie LIFO/FIFO."],
  [2026,"Rechnungslegung","Basis","Was fordert Bewertungsstetigkeit?","Einmal gewählte Ansatz- und Bewertungsmethoden sind grundsätzlich beizubehalten."],
  [2027,"Rechnungslegung","Mittel","Wann ist eine Stetigkeitsdurchbrechung vertretbar?","Etwa bei Rechtsänderung, besserem Bild der VFE-Lage, Vereinfachung oder Konzernvorgabe; nicht bloß bei Managementwechsel."],
  [2028,"Rechnungslegung","Basis","Was bedeutet Wesentlichkeit?","Unwesentliche Sachverhalte dürfen wirtschaftlich vereinfacht behandelt werden, ohne den Abschluss unrichtig zu machen."],
  // Ansatz und Bewertung
  [2029,"Rechnungslegung","Basis","Zentrales Kriterium eines Vermögensgegenstands?","Selbstständige Verkehrsfähigkeit bzw. Verwertbarkeit als objektivierbares Schuldendeckungspotenzial."],
  [2030,"Rechnungslegung","Mittel","Selbst geschaffene immaterielle VG des AV: Ansatz?","Aktivierungswahlrecht, soweit kein Verbot greift; bei Kapitalgesellschaften regelmäßig Ausschüttungssperre."],
  [2031,"Rechnungslegung","Basis","Welche selbst geschaffenen immateriellen Werte dürfen nicht aktiviert werden?","Insbesondere Marken, Drucktitel, Verlagsrechte, Kundenlisten und vergleichbare Werte."],
  [2032,"Rechnungslegung","Basis","Anlage- und Umlaufvermögen unterscheiden.","AV dient dauerhaft dem Geschäftsbetrieb; nicht dauerhaft dienende Werte gehören grundsätzlich zum UV."],
  [2033,"Rechnungslegung","Basis","Originärer Firmenwert: Ansatz?","Ansatzverbot; nur der entgeltlich erworbene derivative Firmenwert ist aktivierbar."],
  [2034,"Rechnungslegung","Mittel","Firmenwert bei nicht verlässlich schätzbarer Nutzungsdauer?","Planmäßige Abschreibung über zehn Jahre."],
  [2035,"Rechnungslegung","Mittel","Welche Aufwendungen dürfen nach § 248 Abs. 1 HGB nicht aktiviert werden?","Gründung, Eigenkapitalbeschaffung und Abschluss von Versicherungsverträgen."],
  [2036,"Rechnungslegung","Mittel","Wer bilanziert unter Eigentumsvorbehalt?","Regelmäßig der Käufer als wirtschaftlicher Eigentümer."],
  [2037,"Rechnungslegung","Mittel","Wer bilanziert bei Sicherungsübereignung?","Regelmäßig der Sicherungsgeber, solange Chancen und Risiken bei ihm verbleiben."],
  [2038,"Rechnungslegung","Mittel","Warum wird ein RAP aufgelöst statt abgeschrieben?","Ein RAP ist kein Vermögensgegenstand, sondern ein periodischer Verrechnungsposten."],
  [2039,"Rechnungslegung","Basis","Wie wird ein Disagio behandelt?","Wahlrecht: als aRAP aktivieren und über Laufzeit auflösen oder sofort als Zinsaufwand erfassen."],
  [2040,"Rechnungslegung","Mittel","Aktiver RAP und geleistete Anzahlung unterscheiden.","RAP wird zu Aufwand; Anzahlung geht später in einen aktiven Vermögensposten ein."],
  [2041,"Rechnungslegung","Basis","Wie definiert sich bilanzielles Eigenkapital?","Residualgröße aus Vermögen minus Schulden und sonstigen passiven Posten."],
  [2042,"Rechnungslegung","Mittel","Wann kann Mezzaninkapital Eigenkapital sein?","Bei Verlustteilnahme, Nachrangigkeit und hinreichend langfristiger Überlassung."],
  [2043,"Rechnungslegung","Basis","Welche Voraussetzungen hat eine Schuld?","Wirtschaftliche Verpflichtung, Greifbarkeit, Quantifizierbarkeit und wirtschaftliche Verursachung vor dem Stichtag."],
  [2044,"Rechnungslegung","Basis","Verbindlichkeit und Rückstellung unterscheiden.","Verbindlichkeit ist dem Grunde und der Höhe nach sicher; bei Rückstellung ist Grund und/oder Höhe ungewiss."],
  [2045,"Rechnungslegung","Mittel","Wann ist eine Instandhaltungsrückstellung zulässig?","Wenn unterlassene Instandhaltung in den ersten drei Monaten des Folgejahres nachgeholt wird."],
  [2046,"Rechnungslegung","Basis","Was sind Haftungsverhältnisse?","Eventualverbindlichkeiten mit unwahrscheinlicher Inanspruchnahme; regelmäßig Angabe statt Passivierung."],
  [2047,"Rechnungslegung","Basis","Was gehört zu Anschaffungskosten?","Preis minus Nachlässe plus zurechenbare Nebenkosten, Betriebsbereitschaftskosten und nachträgliche AK."],
  [2048,"Rechnungslegung","Mittel","Was gehört grundsätzlich nicht zu Anschaffungskosten?","Allgemeine Verwaltung, künftig selbstständige Leistungen, Wartung und kalkulatorische Kosten."],
  [2049,"Rechnungslegung","Basis","Wie wird Skonto bei Anschaffungskosten behandelt?","Als Anschaffungspreisminderung."],
  [2050,"Rechnungslegung","Basis","Was sind Herstellungskosten?","Aufwendungen für Herstellung, Erweiterung oder wesentliche Verbesserung über den ursprünglichen Zustand hinaus."],
  [2051,"Rechnungslegung","Mittel","Welche HK-Bestandteile sind Wahlrechte?","Angemessene Verwaltungskosten, bestimmte Sozialkosten und Fremdkapitalzinsen während der Herstellung."],
  [2052,"Rechnungslegung","Basis","Welche Kosten dürfen nicht in HK einbezogen werden?","Vertriebskosten, Forschungskosten und kalkulatorische Kosten."],
  [2053,"Rechnungslegung","Basis","Forschung und Entwicklung unterscheiden.","Forschungskosten dürfen nicht aktiviert werden; Entwicklungskosten können unter Voraussetzungen aktiviert werden."],
  [2054,"Rechnungslegung","Basis","Wann beginnt die planmäßige Abschreibung?","Mit wirtschaftlicher Verfügungsmacht beziehungsweise Betriebsbereitschaft, nicht erst mit Nutzung."],
  [2055,"Rechnungslegung","Mittel","Wie wird im Zugangsjahr abgeschrieben?","Monatsgenau pro rata temporis; der Zugangsmonat zählt voll."],
  [2056,"Rechnungslegung","Mittel","Welche Abschreibungsmethoden nennt das Skript?","Linear, geometrisch-degressiv, progressiv und leistungsabhängig."],
  [2057,"Rechnungslegung","Mittel","Wann kann degressiv auf linear gewechselt werden?","Wenn der Wechsel im Plan vorgesehen ist, typischerweise sobald der lineare Betrag höher wird."],
  [2058,"Rechnungslegung","Mittel","Dauernde Wertminderung bei abnutzbarem AV: Faustregel?","Wert liegt voraussichtlich während etwa der Hälfte der Restnutzungsdauer unter dem planmäßigen Buchwert."],
  [2059,"Rechnungslegung","Mittel","Wie bestimmst du den beizulegenden Wert weitergenutzten AV?","Regelmäßig über Wiederbeschaffungszeitwert bzw. Neuwert abzüglich fiktiver Abschreibungen."],
  [2060,"Rechnungslegung","Mittel","Welche Ausnahme gilt vom Wertaufholungsgebot?","Außerplanmäßige Abschreibungen auf den derivativen Firmenwert dürfen nicht zugeschrieben werden."],
  [2061,"Rechnungslegung","Mittel","Was ist Festbewertung?","Vereinfachung für regelmäßig ersetzte, wertmäßig nachrangige und wenig schwankende Bestände; Inventur grundsätzlich alle drei Jahre."],
  [2062,"Rechnungslegung","Mittel","Was ist Gruppenbewertung?","Gleichartige oder annähernd gleichwertige bewegliche Werte werden mit gewogenem Durchschnitt bewertet."],
  [2063,"Rechnungslegung","Basis","LIFO und FIFO ausgeschrieben?","Last In, First Out und First In, First Out."],
  [2064,"Rechnungslegung","Mittel","Welche Verbrauchsfolge ist bei verderblichen Waren sachgerecht?","FIFO, weil ältere Bestände tatsächlich zuerst verbraucht werden müssen."],
  [2065,"Rechnungslegung","Mittel","Welche Wirkung hat LIFO bei Inflation?","Häufig entstehen stille Reserven, weil ältere niedrigere Anschaffungswerte im Endbestand verbleiben."],
  [2066,"Rechnungslegung","Mittel","Was ist retrograde Bewertung?","Nettoverkaufserlös minus noch anfallende Herstellungs-, Vertriebs-, Verwaltungs- und weitere notwendige Kosten."],
  [2067,"Rechnungslegung","Basis","Uneinbringliche und zweifelhafte Forderung?","Uneinbringlich vollständig abschreiben; zweifelhaft auf wahrscheinlichen Wert einzelwertberichtigen."],
  [2068,"Rechnungslegung","Mittel","Auf welche Basis wird eine EWB berechnet?","Auf den Nettoforderungsbetrag; Umsatzsteuer erst bei Uneinbringlichkeit korrigieren."],
  [2069,"Rechnungslegung","Mittel","Wozu dient die Pauschalwertberichtigung?","Für das allgemeine Ausfallrisiko des übrigen Nettoforderungsbestands."],
  // Passiva, Eigenkapital und Abschluss
  [2070,"Rechnungslegung","Basis","Wie werden Verbindlichkeiten bewertet?","Mit dem Erfüllungsbetrag nach § 253 Abs. 1 Satz 2 HGB."],
  [2071,"Rechnungslegung","Mittel","Dürfen unverzinsliche Verbindlichkeiten abgezinst werden?","Nein, handelsrechtlich grundsätzlich nicht."],
  [2072,"Rechnungslegung","Mittel","Fremdwährungsverbindlichkeit über ein Jahr Restlaufzeit?","Devisenkassamittelkurs unter Beachtung von Realisations- und Imparitätsprinzip."],
  [2073,"Rechnungslegung","Mittel","Fremdwährungsverbindlichkeit bis ein Jahr Restlaufzeit?","Devisenkassamittelkurs ohne Anschaffungswertbegrenzung; auch unrealisierte Kursgewinne können entstehen."],
  [2074,"Rechnungslegung","Basis","Wie werden Rückstellungen bewertet?","Mit dem nach vernünftiger kaufmännischer Beurteilung notwendigen Erfüllungsbetrag."],
  [2075,"Rechnungslegung","Mittel","Welche Rückstellungen müssen abgezinst werden?","Rückstellungen mit Restlaufzeit über einem Jahr, grundsätzlich mit laufzeitadäquatem Durchschnittszins."],
  [2076,"Rechnungslegung","Mittel","Wie werden Pensionsrückstellungen abgezinst?","Mit dem 10-Jahres-Durchschnittszins; pauschal kann eine Restlaufzeit von 15 Jahren angesetzt werden."],
  [2077,"Rechnungslegung","Mittel","Wie wird die Aufzinsung einer Rückstellung gebucht?","Zinsaufwand an Rückstellung."],
  [2078,"Rechnungslegung","Basis","Welche Größenmerkmale nutzt § 267 HGB?","Bilanzsumme, Umsatzerlöse und durchschnittliche Arbeitnehmerzahl."],
  [2079,"Rechnungslegung","Mittel","Welche Grenzen nennt das Skript für Kleinst-Kapitalgesellschaften?","450.000 € Bilanzsumme, 900.000 € Umsatz und 10 Arbeitnehmer; zwei von drei Kriterien."],
  [2080,"Rechnungslegung","Mittel","Welche Grenzen nennt das Skript für kleine Kapitalgesellschaften?","7,5 Mio. € Bilanzsumme, 15 Mio. € Umsatz und 50 Arbeitnehmer."],
  [2081,"Rechnungslegung","Mittel","Welche Grenzen nennt das Skript für mittelgroße Kapitalgesellschaften?","25 Mio. € Bilanzsumme, 50 Mio. € Umsatz und 250 Arbeitnehmer."],
  [2082,"Rechnungslegung","Mittel","Wie werden kapitalmarktorientierte Kapitalgesellschaften eingestuft?","Unabhängig von den tatsächlichen Merkmalen als große Kapitalgesellschaften."],
  [2083,"Rechnungslegung","Basis","Welche Hauptposten hat das Eigenkapital einer Kapitalgesellschaft?","Gezeichnetes Kapital, Kapitalrücklage, Gewinnrücklagen, Vortrag sowie Jahresergebnis bzw. Bilanzgewinn/-verlust."],
  [2084,"Rechnungslegung","Mittel","Wie werden nicht eingeforderte ausstehende Einlagen ausgewiesen?","Offen vom gezeichneten Kapital absetzen; der Saldo ist das eingeforderte Kapital."],
  [2085,"Rechnungslegung","Mittel","Wo stehen eingeforderte, noch nicht eingezahlte Einlagen?","Als Forderung auf der Aktivseite."],
  [2086,"Rechnungslegung","Basis","Was gehört in die Kapitalrücklage?","Insbesondere Agio, Erlöse aus Wandlungsrechten und bestimmte Gesellschafterzuzahlungen."],
  [2087,"Rechnungslegung","Basis","Welche Arten von Gewinnrücklagen gibt es?","Gesetzliche, Rücklage für Anteile an herrschenden Unternehmen, satzungsmäßige und andere Gewinnrücklagen."],
  [2088,"Rechnungslegung","Mittel","Wie hoch ist die gesetzliche Rücklage der AG?","Grundsätzlich 5 % des bereinigten Jahresüberschusses bis relevante Rücklagen 10 % des Grundkapitals erreichen."],
  [2089,"Rechnungslegung","Mittel","Welche gesetzliche Rücklage bildet eine UG?","Ein Viertel des um Verlustvortrag verminderten Jahresüberschusses bis zur möglichen Kapitalerhöhung auf 25.000 €."],
  [2090,"Rechnungslegung","Mittel","Wie werden eigene Anteile beim Erwerb bilanziert?","Nennbetrag offen vom gezeichneten Kapital absetzen; Mehrbetrag mit freien Rücklagen verrechnen; Nebenkosten Aufwand."],
  [2091,"Rechnungslegung","Basis","Was ist ein nicht durch Eigenkapital gedeckter Fehlbetrag?","Übersteigen Verluste das Eigenkapital, wird der Differenzbetrag auf der Aktivseite gesondert ausgewiesen."],
  [2092,"Rechnungslegung","Basis","Was sind latente Steuern?","Künftige Steuerbelastungen oder -entlastungen aus temporären Differenzen zwischen Handels- und Steuerbilanz."],
  [2093,"Rechnungslegung","Basis","Temporäre und permanente Differenzen?","Temporäre bauen sich künftig ab und erzeugen Latenzen; permanente nicht."],
  [2094,"Rechnungslegung","Mittel","Wann entstehen passive latente Steuern?","Aktivum HB größer als StB oder Passivum HB kleiner als StB, wenn künftig Steuerbelastung folgt."],
  [2095,"Rechnungslegung","Mittel","Wann entstehen aktive latente Steuern?","Aktivum HB kleiner als StB oder Passivum HB größer als StB; ggf. nutzbare Verlustvorträge."],
  [2096,"Rechnungslegung","Basis","Aktive und passive Steuerlatenzen: Ansatz?","Passiver Überhang Pflicht; aktiver Überhang Wahlrecht mit Ausschüttungssperre."],
  [2097,"Rechnungslegung","Mittel","Werden latente Steuern abgezinst?","Nein; Bewertung mit erwartetem unternehmensindividuellem Steuersatz."],
  [2098,"Rechnungslegung","Basis","Wie ist die GuV einer Kapitalgesellschaft darzustellen?","In Staffelform nach § 275 HGB, wahlweise Gesamt- oder Umsatzkostenverfahren."],
  [2099,"Rechnungslegung","Mittel","Gesamtkostenverfahren: Kennzeichen?","Gesamtleistung wird den gesamten Aufwendungen gegenübergestellt; Gliederung nach Aufwandsarten."],
  [2100,"Rechnungslegung","Mittel","Umsatzkostenverfahren: Kennzeichen?","Umsatzerlöse werden den Kosten der verkauften Leistungen gegenübergestellt; Gliederung nach Funktionen."],
  [2101,"Rechnungslegung","Basis","Welche Funktionen erfüllt der Anhang?","Erläuterung, Ergänzung, Entlastung und Korrektur."],
  [2102,"Rechnungslegung","Mittel","Was ist ein Nachtragsbericht?","Anhangangabe über bedeutsame Vorgänge nach Geschäftsjahresende, die nicht in Bilanz oder GuV erfasst werden."],
  [2103,"Rechnungslegung","Basis","Ist der Lagebericht Teil des Jahresabschlusses?","Nein; er ist ein zusätzlicher Bericht und ab mittelgroßen Kapitalgesellschaften grundsätzlich Pflicht."],
  [2104,"Rechnungslegung","Mittel","Welche Kernbestandteile hat ein Lagebericht?","Grundlagen, Wirtschaftsbericht sowie Prognose-, Chancen- und Risikobericht."],
  [2105,"Rechnungslegung","Basis","Welche Größenklassen sind grundsätzlich prüfungspflichtig?","Mittelgroße und große Kapitalgesellschaften und vergleichbare haftungsbeschränkte Personenhandelsgesellschaften."],
  [2106,"Rechnungslegung","Mittel","Welche Offenlegungsfrist gilt grundsätzlich?","Maximal zwölf Monate nach dem Abschlussstichtag; bei kapitalmarktorientierten Gesellschaften vier Monate."],
  [2107,"Rechnungslegung","Mittel","Welche Erleichterung haben Kleinst-Kapitalgesellschaften?","Unter Voraussetzungen genügt die Hinterlegung der Bilanz."],
  [2108,"Rechnungslegung","Mittel","Welche Offenlegungserleichterung haben kleine Kapitalgesellschaften?","Im Wesentlichen Bilanz und verkürzter Anhang; die GuV muss nicht offengelegt werden."],
] .map(([id,topic,level,q,a]) => ({id,topic,level,q,a,box:1}));
const calculationCards = [
  [3001,"Investition & Finanzierung","Rechnung","Kapitalwert: A0 = 50.000 €, Rückflüsse 20.000 € für 3 Jahre, i = 5 %. Wie hoch ist C0?","C0 = -50.000 + 20.000/1,05 + 20.000/1,05² + 20.000/1,05³ = ca. 4.465 €. Die Investition ist vorteilhaft."],
  [3002,"Investition & Finanzierung","Rechnung","Break-even: Fixkosten 60.000 €, Preis 50 €, variable Stückkosten 30 €. Wie hoch ist die Gewinnschwelle?","xBE = 60.000/(50-30) = 3.000 Stück."],
  [3003,"Investition & Finanzierung","Rechnung","Eine Anlage kostet 120.000 €, Restwert 20.000 €, Nutzungsdauer 5 Jahre. Kalkulatorische Abschreibung?","(120.000-20.000)/5 = 20.000 € pro Jahr."],
  [3004,"Investition & Finanzierung","Rechnung","Anschaffungswert 100.000 €, Restwert 10.000 €. Wie hoch ist die durchschnittliche Kapitalbindung?","(100.000+10.000)/2 = 55.000 €."],
  [3005,"Investition & Finanzierung","Rechnung","Gewinn 12.000 €, kalkulatorische Zinsen 3.000 €, durchschnittliche Kapitalbindung 60.000 €. Bruttorentabilität?","(12.000+3.000)/60.000 × 100 = 25 %."],
  [3006,"Investition & Finanzierung","Rechnung","Investition 90.000 €, jährlicher Rückfluss 22.500 €. Statische Amortisationsdauer?","90.000/22.500 = 4 Jahre."],
  [3007,"Investition & Finanzierung","Rechnung","2 % Skonto, Zahlungsziel 30 Tage, Skontofrist 10 Tage. Effektivzins des Lieferantenkredits?","2/98 × 360/20 × 100 = ca. 36,73 % p. a."],
  [3008,"Investition & Finanzierung","Rechnung","Alter Kurs 24 €, Bezugskurs 16 €, Bezugsverhältnis 3:1. Wert des Bezugsrechts?","(24-16)/(3+1) = 2 € je Altaktie."],
  [3009,"Investition & Finanzierung","Rechnung","Darlehen 100.000 €, konstante Tilgung über 5 Jahre, Zins 6 %. Kapitaldienst im ersten Jahr?","Tilgung 20.000 €, Zins 6.000 €, Kapitaldienst 26.000 €."],
  [3010,"Investition & Finanzierung","Rechnung","Barwert einer ewigen Rente von 8.000 € bei 4 %?","8.000/0,04 = 200.000 €."],
  [3101,"Rechnungslegung","Bilanzierungsfall","Maschine: Kaufpreis 100.000 €, Rabatt 5.000 €, Fracht 2.000 €, Montage 3.000 €. Anschaffungskosten?","100.000-5.000+2.000+3.000 = 100.000 €. Aktivierung zu 100.000 €."],
  [3102,"Rechnungslegung","Bilanzierungsfall","Maschine 120.000 €, Nutzungsdauer 10 Jahre, Zugang 1. April, linear. Abschreibung im Zugangsjahr?","Jahres-AfA 12.000 €; April bis Dezember sind 9 Monate: 9.000 €."],
  [3103,"Rechnungslegung","Bilanzierungsfall","Forderung brutto 11.900 €, erwarteter Ausfall 40 %. Wie hoch ist die EWB?","Nettoforderung 10.000 €. EWB = 40 % von 10.000 € = 4.000 €. Umsatzsteuer wird erst bei Uneinbringlichkeit korrigiert."],
  [3104,"Rechnungslegung","Bilanzierungsfall","Vorrat AK 80.000 €, beizulegender Wert am Stichtag 68.000 €. Bilanzansatz?","68.000 € wegen strengem Niederstwertprinzip; Abschreibung 12.000 €."],
  [3105,"Rechnungslegung","Bilanzierungsfall","Grundstück Buchwert 500.000 €, Wert nur vorübergehend 450.000 €. Muss abgeschrieben werden?","Im nicht abnutzbaren Anlagevermögen besteht bei nur vorübergehender Wertminderung grundsätzlich keine Abschreibungspflicht."],
  [3106,"Rechnungslegung","Bilanzierungsfall","Rückstellung: erwartete Zahlung in 2 Jahren 50.000 €, angenommener Zinssatz 3 %. Barwert?","50.000/1,03² = ca. 47.130 €. In der Praxis ist der maßgebliche HGB-Durchschnittszins zu verwenden."],
  [3107,"Rechnungslegung","Bilanzierungsfall","Miete 12.000 € wird am 1. Oktober für 12 Monate im Voraus gezahlt. Aktiver RAP zum 31.12.?","9 von 12 Monaten betreffen das Folgejahr: 12.000 × 9/12 = 9.000 € aktiver RAP."],
  [3108,"Rechnungslegung","Bilanzierungsfall","Kaufpreis Unternehmen 900.000 €, Zeitwert Vermögen 1.200.000 €, Schulden 400.000 €. Derivativer GoF?","Reinvermögen 800.000 €; GoF = 900.000-800.000 = 100.000 €."],
  [3109,"Rechnungslegung","Bilanzierungsfall","HB-Aktivwert 150.000 €, Steuerbilanzwert 120.000 €, Steuersatz 30 %. Passive latente Steuer?","Temporäre Differenz 30.000 € × 30 % = 9.000 € passive latente Steuer."],
  [3110,"Rechnungslegung","Bilanzierungsfall","Eine Verbindlichkeit von 100.000 USD wird bei Entstehung mit 0,90 €/USD und am Stichtag mit 0,95 €/USD bewertet. Erfüllungsbetrag?","Stichtagswert 95.000 €. Gegenüber 90.000 € entstehen 5.000 € Aufwand, vorbehaltlich der Regeln zur Restlaufzeit."],
  [3111,"Rechnungslegung","Bilanzierungsfall","Herstellung: Material 40.000 €, Fertigung 30.000 €, Verwaltung 5.000 €, Vertrieb 8.000 €. Untergrenze ohne weitere Gemeinkosten?","Mindestens 70.000 €. Verwaltung kann Wahlrecht sein; Vertrieb darf nicht aktiviert werden."],
  [3112,"Rechnungslegung","Bilanzierungsfall","Drohender Verlust aus schwebendem Geschäft 25.000 €, davon 7.000 € durch Vorratsabschreibung erfasst. Rückstellung?","Nur der verbleibende Verpflichtungsüberschuss von 18.000 € wird als Drohverlustrückstellung erfasst."],
  [3113,"Rechnungslegung","Bilanzierungsfall","Eine außerplanmäßig auf 60.000 € abgeschriebene Maschine hat fortgeführte AHK von 75.000 € und einen Wert von 82.000 €. Zuschreibung?","Zuschreibung auf maximal 75.000 €, also 15.000 €."],
  [3114,"Rechnungslegung","Bilanzierungsfall","Forderungsbestand netto 500.000 €, Einzelwertberichtigungen 20.000 €, pauschales Ausfallrisiko 2 %. PWB?","Bemessungsgrundlage 480.000 €; PWB = 9.600 €."],
] .map(([id,topic,level,q,a]) => ({id,topic,level,q,a,box:1}));


const initialCards = [
  { id: 1, topic: "Investition & Finanzierung", level: "Basis", q: "Wann ist eine Investition nach der Kapitalwertmethode vorteilhaft?", a: "Kapitalwert > 0: vorteilhaft. C₀ = -A₀ + Summe der abgezinsten Einzahlungsüberschüsse + abgezinster Liquidationserlös.", box: 1 },
  { id: 2, topic: "Investition & Finanzierung", level: "Basis", q: "Was ist der interne Zinsfuß?", a: "Der Zinssatz, bei dem der Kapitalwert genau null ist. Es gilt: interner Zinsfuß > Kalkulationszinssatz → Investition vorteilhaft.", box: 1 },
  { id: 3, topic: "Investition & Finanzierung", level: "Basis", q: "Welche vier statischen Investitionsrechnungen gibt es?", a: "Kostenvergleich, Gewinnvergleich, Rentabilitätsvergleich und statische Amortisationsrechnung.", box: 1 },
  { id: 4, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie lautet die Entscheidungsregel der Gewinnvergleichsrechnung?", a: "Wähle die Alternative mit dem höchsten durchschnittlichen Periodengewinn. Absolut vorteilhaft ist eine Investition bei Gewinn > 0.", box: 1 },
  { id: 5, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie berechnet sich die Bruttorentabilität?", a: "(Kalkulatorischer Gewinn + kalkulatorische Kapitalkosten) / durchschnittliche Kapitalbindung × 100.", box: 1 },
  { id: 6, topic: "Investition & Finanzierung", level: "Schwer", q: "Was bedeutet Steuerparadoxon?", a: "Eine vor Steuern unvorteilhafte Investition kann nach Steuern vorteilhaft werden, wenn Steuerentlastungen und der niedrigere Nachsteuerzins den Kapitalwert ausreichend erhöhen.", box: 1 },
  { id: 7, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie wird die statische Amortisationsdauer nach der Durchschnittsmethode berechnet?", a: "Anschaffungsauszahlung / durchschnittlicher jährlicher Rückfluss. Näherungsweise: Anschaffungsauszahlung / (Gewinn + Abschreibung).", box: 1 },
  { id: 8, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie berechnet sich die durchschnittliche Kapitalbindung bei linearem Abbau?", a: "(Anschaffungsauszahlung + Liquidationserlös) / 2.", box: 1 },
  { id: 9, topic: "Investition & Finanzierung", level: "Basis", q: "Was unterscheidet statische von dynamischen Investitionsverfahren?", a: "Statische Verfahren arbeiten meist mit Durchschnitts- und Erfolgsgrößen. Dynamische Verfahren berücksichtigen Zahlungszeitpunkte und Zinseszinsen über die gesamte Nutzungsdauer.", box: 1 },
  { id: 10, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie wird eine Annuität aus dem Kapitalwert ermittelt?", a: "Annuität = Kapitalwert × Annuitätenfaktor. Eine positive Annuität bedeutet Vorteilhaftigkeit.", box: 1 },
  { id: 11, topic: "Investition & Finanzierung", level: "Basis", q: "Was ist offene Selbstfinanzierung?", a: "Einbehalten bereits ausgewiesener Gewinne, etwa durch Einstellung in Gewinnrücklagen. Sie ist Innen- und Eigenfinanzierung.", box: 1 },
  { id: 12, topic: "Investition & Finanzierung", level: "Mittel", q: "Warum ist Finanzierung aus Rückstellungsgegenwerten Innenfremdfinanzierung?", a: "Aufwand entsteht heute, die Auszahlung später. Die Mittel stammen aus dem Umsatzprozess; Rückstellungen sind bilanziell Fremdkapital.", box: 1 },
  { id: 13, topic: "Investition & Finanzierung", level: "Basis", q: "Was unterscheidet Annuitäten-, Tilgungs- und endfälliges Darlehen?", a: "Annuität: konstante Rate. Tilgungsdarlehen: konstante Tilgung, sinkende Rate. Endfällig: gesamte Tilgung am Laufzeitende.", box: 1 },
  { id: 14, topic: "Investition & Finanzierung", level: "Mittel", q: "Wozu dient das Bezugsrecht bei einer Kapitalerhöhung?", a: "Es schützt Altaktionäre vor Vermögens- und Stimmrechtsverwässerung.", box: 1 },
  { id: 15, topic: "Investition & Finanzierung", level: "Mittel", q: "Wie berechnet sich der rechnerische Wert eines Bezugsrechts?", a: "(Alter Börsenkurs - Bezugskurs) / (Bezugsverhältnis + 1).", box: 1 },
  { id: 16, topic: "Investition & Finanzierung", level: "Basis", q: "Was ist echtes Factoring?", a: "Laufender Verkauf von Forderungen, bei dem das Ausfallrisiko auf den Factor übergeht. Finanzierung, Dienstleistung und Delkredere können kombiniert werden.", box: 1 },
  { id: 17, topic: "Investition & Finanzierung", level: "Mittel", q: "Was ist der Lohmann-Ruchti-Effekt?", a: "Reinvestierte Abschreibungsgegenwerte können die Kapazität erweitern, ohne dass zusätzliches Kapital von außen zugeführt wird.", box: 1 },
  { id: 18, topic: "Investition & Finanzierung", level: "Mittel", q: "Warum kann ein Lieferantenkredit sehr teuer sein?", a: "Die Kosten bestehen im entgangenen Skonto. Der auf das zusätzliche Zahlungsziel hochgerechnete Effektivzins kann deutlich über Bankkreditzinsen liegen.", box: 1 },
  { id: 19, topic: "Rechnungslegung", level: "Basis", q: "Wie lautet das Standard-Prüfschema einer Bilanzierungsaufgabe?", a: "1. Ansatz dem Grunde nach, 2. Ausweis, 3. Bewertung der Höhe nach, 4. Buchungssatz. Gesetzesstellen nennen.", box: 1 },
  { id: 20, topic: "Rechnungslegung", level: "Basis", q: "Was besagt das Realisationsprinzip?", a: "Gewinne dürfen nach § 252 Abs. 1 Nr. 4 HGB erst ausgewiesen werden, wenn sie am Abschlussstichtag realisiert sind.", box: 1 },
  { id: 21, topic: "Rechnungslegung", level: "Basis", q: "Was besagt das Imparitätsprinzip?", a: "Drohende Verluste werden vor Realisation berücksichtigt, Gewinne dagegen erst bei Realisation.", box: 1 },
  { id: 22, topic: "Rechnungslegung", level: "Mittel", q: "Wertaufhellend oder wertbegründend: Was ist der Unterschied?", a: "Wertaufhellend sind spätere Erkenntnisse über bereits am Stichtag bestehende Verhältnisse. Wertbegründend ist ein erst nach dem Stichtag entstandenes Ereignis.", box: 1 },
  { id: 23, topic: "Rechnungslegung", level: "Basis", q: "Wann ist ein aktiver RAP zu bilden?", a: "Ausgabe vor dem Stichtag und Aufwand für eine bestimmte Zeit danach, § 250 Abs. 1 HGB.", box: 1 },
  { id: 24, topic: "Rechnungslegung", level: "Mittel", q: "Wie wird ein derivativer Geschäfts- oder Firmenwert berechnet?", a: "Kaufpreis - Buchwert Aktiva + Buchwert Schulden - stille Reserven + stille Lasten.", box: 1 },
  { id: 25, topic: "Rechnungslegung", level: "Mittel", q: "Welche Bestandteile gehören zur Herstellungskostenuntergrenze?", a: "Material- und Fertigungseinzelkosten, Sondereinzelkosten der Fertigung, angemessene Material- und Fertigungsgemeinkosten sowie fertigungsbedingter Werteverzehr des Anlagevermögens.", box: 1 },
  { id: 26, topic: "Rechnungslegung", level: "Mittel", q: "Gemildertes vs. strenges Niederstwertprinzip?", a: "AV: grundsätzlich Abschreibung nur bei dauernder Wertminderung. UV: Abschreibung auch bei vorübergehender Wertminderung.", box: 1 },
  { id: 27, topic: "Rechnungslegung", level: "Mittel", q: "Wann wird eine Drohverlustrückstellung gebildet?", a: "Wenn aus einem schwebenden Geschäft ein Verpflichtungsüberschuss droht, § 249 Abs. 1 S. 1 HGB. Bereits bilanzierte Vorräte sind vorrangig abzuschreiben.", box: 1 },
  { id: 28, topic: "Rechnungslegung", level: "Schwer", q: "Wie werden Rückstellungen mit mehr als einem Jahr Restlaufzeit bewertet?", a: "Mit dem notwendigen Erfüllungsbetrag und grundsätzlich abgezinst, § 253 Abs. 1 und 2 HGB.", box: 1 },
  { id: 29, topic: "Rechnungslegung", level: "Mittel", q: "Was gilt für die gesetzliche Rücklage einer AG?", a: "Grundsätzlich 5 % des um einen Verlustvortrag verminderten Jahresüberschusses, bis gesetzliche Rücklage und relevante Kapitalrücklage 10 % des Grundkapitals erreichen, § 150 Abs. 2 AktG.", box: 1 },
  { id: 30, topic: "Rechnungslegung", level: "Mittel", q: "Wie lautet die 2-aus-3-Regel für Größenklassen?", a: "Zwei von drei Merkmalen müssen an zwei aufeinanderfolgenden Stichtagen über- oder unterschritten werden: Bilanzsumme, Umsatz, Arbeitnehmer.", box: 1 },
  { id: 31, topic: "Rechnungslegung", level: "Mittel", q: "Wie werden eigene Anteile beim Erwerb bilanziert?", a: "Nennbetrag offen vom gezeichneten Kapital absetzen; Mehrbetrag mit frei verfügbaren Rücklagen verrechnen; Nebenkosten sofort als Aufwand.", box: 1 },
  { id: 32, topic: "Rechnungslegung", level: "Schwer", q: "Wann entstehen passive latente Steuern?", a: "Insbesondere wenn der Buchwert eines Aktivpostens in der Handelsbilanz höher als in der Steuerbilanz ist oder ein Passivposten niedriger ist und sich die Differenz künftig abbaut.", box: 1 },
];

const coreQuiz = [
  { topic: "Investition & Finanzierung", q: "Ein Projekt hat bei 10 % einen Kapitalwert von +14.735 €. Welche Aussage ist richtig?", options: ["Das Projekt ist unvorteilhaft", "Das Projekt erwirtschaftet genau 10 %", "Das Projekt ist vorteilhaft", "Die Amortisationsdauer beträgt 14.735 Jahre"], correct: 2, explanation: "Ein positiver Kapitalwert bedeutet, dass die geforderte Mindestverzinsung übertroffen wird." },
  { topic: "Investition & Finanzierung", q: "Welche Größe wird bei der Kapitalwertmethode abgezinst?", options: ["Nur Abschreibungen", "Ein- und Auszahlungen", "Nur Gewinne", "Nur das Eigenkapital"], correct: 1, explanation: "Dynamische Verfahren basieren auf Zahlungen und deren zeitlichem Anfall." },
  { topic: "Investition & Finanzierung", q: "Welche Investition ist nach der internen Zinsfußmethode absolut vorteilhaft?", options: ["r < i", "r = 0", "r > i", "C₀ < 0"], correct: 2, explanation: "Die interne Verzinsung muss den Kalkulationszins übersteigen." },
  { topic: "Investition & Finanzierung", q: "Welche Finanzierungsform ist Innen- und Eigenfinanzierung?", options: ["Bankdarlehen", "Offene Selbstfinanzierung", "Kapitalerhöhung", "Lieferantenkredit"], correct: 1, explanation: "Einbehaltene Gewinne entstehen innen und erhöhen das Eigenkapital." },
  { topic: "Investition & Finanzierung", q: "Bei welchem Darlehen bleibt der Kapitaldienst grundsätzlich konstant?", options: ["Endfälliges Darlehen", "Tilgungsdarlehen", "Annuitätendarlehen", "Lieferantenkredit"], correct: 2, explanation: "Beim Annuitätendarlehen bleibt die Rate konstant; Zins- und Tilgungsanteil verschieben sich." },
  { topic: "Investition & Finanzierung", q: "Was schützt das Bezugsrecht?", options: ["Nur vor Kursanstieg", "Vor Verwässerung", "Vor Insolvenz", "Vor Dividenden"], correct: 1, explanation: "Altaktionäre sollen ihre Beteiligungs- und Vermögensposition wahren können." },
  { topic: "Rechnungslegung", q: "Ein Kunde meldet im Januar Insolvenz an; die wirtschaftlichen Schwierigkeiten bestanden bereits am 31.12. Wie ist das einzuordnen?", options: ["Wertbegründend", "Wertaufhellend", "Immer erfolgsneutral", "Nicht bilanzierbar"], correct: 1, explanation: "Die spätere Erkenntnis erhellt Verhältnisse, die am Bilanzstichtag bereits bestanden." },
  { topic: "Rechnungslegung", q: "Wo gilt das strenge Niederstwertprinzip?", options: ["Im Umlaufvermögen", "Nur bei Grundstücken", "Nur bei Rückstellungen", "Im gesamten Anlagevermögen"], correct: 0, explanation: "Im Umlaufvermögen ist auch bei vorübergehender Wertminderung abzuschreiben." },
  { topic: "Rechnungslegung", q: "Welche Kosten dürfen nicht in Herstellungskosten einbezogen werden?", options: ["Materialeinzelkosten", "Fertigungseinzelkosten", "Vertriebskosten", "Materialgemeinkosten"], correct: 2, explanation: "Vertriebskosten dürfen nicht in die Herstellungskosten einbezogen werden." },
  { topic: "Rechnungslegung", q: "Was passiert beim Wegfall einer außerplanmäßigen Wertminderung grundsätzlich?", options: ["Keine Änderung", "Zuschreibung bis maximal fortgeführte AHK", "Zuschreibung auf beliebigen Marktwert", "Rückstellung"], correct: 1, explanation: "Es gilt grundsätzlich das Wertaufholungsgebot; die fortgeführten AHK bilden die Obergrenze." },
];

const generatedQuiz = extraCards.slice(0, 100).map((card, idx, pool) => {
  const sameTopic = pool.filter(x => x.topic === card.topic && x.id !== card.id);
  const distractors = [];
  for (let step = 1; distractors.length < 3; step++) {
    const candidate = sameTopic[(idx + step * 7) % sameTopic.length];
    if (candidate && candidate.a !== card.a && !distractors.includes(candidate.a)) distractors.push(candidate.a);
  }
  const correct = idx % 4;
  const options = [...distractors];
  options.splice(correct, 0, card.a);
  return {
    topic: card.topic,
    q: card.q,
    options,
    correct,
    explanation: `Richtig ist: ${card.a}`
  };
});
const multipleChoice = [...coreQuiz, ...generatedQuiz];


const examTasks = [
  { points: 8, topic: "Investition & Finanzierung", title: "Kapitalwert", task: "Eine Anlage kostet 100.000 €. Sie liefert vier Jahre lang 28.000 €, 28.000 €, 30.000 € und 30.000 € Einzahlungsüberschuss. Am Ende fallen zusätzlich 20.000 € Liquidationserlös an. Kalkulationszins: 4 %. Berechne den Kapitalwert und entscheide.", solution: "Barwerte: 28.000/1,04 + 28.000/1,04² + 30.000/1,04³ + 50.000/1,04⁴. Summe ca. 122.221 €. Kapitalwert ca. +22.221 €. Die Investition ist vorteilhaft." },
  { points: 8, topic: "Investition & Finanzierung", title: "Gewinnvergleich", task: "Maschine A erzielt 84.000 € Erlös und 69.200 € Kosten p. a. Maschine B erzielt 105.000 € Erlös und 89.700 € Kosten p. a. Welche ist relativ vorteilhaft?", solution: "Gewinn A = 14.800 €. Gewinn B = 15.300 €. Maschine B ist nach der Gewinnvergleichsrechnung relativ vorteilhaft." },
  { points: 8, topic: "Investition & Finanzierung", title: "Tilgungsplan", task: "Darlehen 250.000 €, Laufzeit 6 Jahre, 8 % p. a., Annuitätendarlehen. Beschreibe die Logik des Tilgungsplans.", solution: "Annuität = Darlehen × Annuitätenfaktor. Jährlich: Zins = Restschuld Jahresanfang × 8 %. Tilgung = Annuität - Zins. Restschuld Ende = Restschuld Anfang - Tilgung. Zins sinkt, Tilgung steigt, Annuität bleibt konstant." },
  { points: 6, topic: "Investition & Finanzierung", title: "Bezugsrecht", task: "Grundkapital 600 Mio. €, Nennwert 5 €, Kapitalerhöhung 150 Mio. €, Börsenkurs 18 €, Bezugskurs 13 €. Berechne Bezugsverhältnis und Bezugsrechtswert.", solution: "Alte Aktien: 600/5 = 120 Mio. Junge Aktien: 150/5 = 30 Mio. Bezugsverhältnis 4:1. Bezugsrecht = (18 - 13)/(4 + 1) = 1 € je Altaktie." },
  { points: 10, topic: "Rechnungslegung", title: "Geschäfts- oder Firmenwert", task: "Kaufpreis 10 Mio. €. Anlagevermögen 6 Mio. € mit 1 Mio. stillen Reserven. Umlaufvermögen 5 Mio. € mit 1,5 Mio. stillen Reserven. Schulden 4 Mio. €. Berechne den GoF.", solution: "Zeitwert Aktiva = 6 + 1 + 5 + 1,5 = 13,5 Mio. €. Reinvermögen = 13,5 - 4 = 9,5 Mio. €. GoF = 10 - 9,5 = 0,5 Mio. €." },
  { points: 8, topic: "Rechnungslegung", title: "Rückstellung", task: "Ein Motorschaden tritt am 30.12. ein und wird am 03.01. für 2.100 € repariert. Prüfe die Handelsbilanz zum 31.12.", solution: "Keine Instandhaltungsrückstellung. Die Reparatur betrifft einen vor dem Stichtag entstandenen Schaden, aber unterlassene Instandhaltung setzt voraus, dass die Maßnahme im alten Geschäftsjahr hätte durchgeführt werden müssen. Der Schaden trat erst am 30.12. auf und das Fahrzeug wäre ohnehin nicht eingesetzt worden." },
  { points: 10, topic: "Rechnungslegung", title: "Herstellungskosten", task: "Ordne zu: Materialeinzelkosten, Fertigungseinzelkosten, Forschung, Sondereinzelkosten der Fertigung, Vertrieb, Verwaltung, freiwillige soziale Leistungen.", solution: "Pflicht: Materialeinzelkosten, Fertigungseinzelkosten, Sondereinzelkosten der Fertigung sowie angemessene produktionsbezogene Gemeinkosten. Wahlrecht: allgemeine Verwaltung und bestimmte soziale Kosten. Verbot: Forschung und Vertrieb." },
  { points: 10, topic: "Investition & Finanzierung", title: "Kapitalwert mit Liquidation", task: "Eine Maschine kostet 80.000 €. Die Einzahlungsüberschüsse betragen in den Jahren 1 bis 4 jeweils 24.000 €. Am Ende von Jahr 4 beträgt der Liquidationserlös 8.000 €. Kalkulationszins 6 %. Berechne den Kapitalwert und entscheide.", solution: "Kapitalwert = -80.000 + 24.000/1,06 + 24.000/1,06² + 24.000/1,06³ + 32.000/1,06⁴. Die Barwerte der Rückflüsse werden addiert und mit der Anfangsauszahlung verglichen. Ein positiver Kapitalwert bedeutet Vorteilhaftigkeit." },
  { points: 8, topic: "Investition & Finanzierung", title: "Break-even und Gewinn", task: "Fixkosten 75.000 €, Verkaufspreis 60 €, variable Stückkosten 35 €. Berechne Break-even-Menge und Gewinn bei 4.000 Stück.", solution: "Deckungsbeitrag je Stück = 60-35 = 25 €. Break-even = 75.000/25 = 3.000 Stück. Gewinn bei 4.000 Stück = 4.000×25-75.000 = 25.000 €." },
  { points: 8, topic: "Investition & Finanzierung", title: "Lieferantenkredit", task: "Zahlungsbedingung: 2 % Skonto innerhalb 10 Tagen, sonst Zahlung nach 40 Tagen. Berechne näherungsweise den Effektivzins des Lieferantenkredits.", solution: "Effektivzins = 2/98 × 360/(40-10) × 100 ≈ 24,49 % p. a. Der Verzicht auf Skonto ist damit sehr teuer." },
  { points: 10, topic: "Investition & Finanzierung", title: "Tilgungsdarlehen", task: "Darlehen 120.000 €, Laufzeit 4 Jahre, 5 % Zins, konstante Tilgung. Erstelle die ersten zwei Jahre des Tilgungsplans.", solution: "Jährliche Tilgung = 120.000/4 = 30.000 €. Jahr 1: Zins 6.000 €, Kapitaldienst 36.000 €, Restschuld 90.000 €. Jahr 2: Zins 4.500 €, Kapitaldienst 34.500 €, Restschuld 60.000 €." },
  { points: 10, topic: "Rechnungslegung", title: "Anschaffungskosten und Abschreibung", task: "Maschine: Listenpreis 150.000 €, Rabatt 10 %, Fracht 4.000 €, Montage 6.000 €. Nutzungsdauer 5 Jahre, Zugang 1. Juli. Bestimme Anschaffungskosten und lineare Abschreibung im Zugangsjahr.", solution: "Preis nach Rabatt = 135.000 €. Anschaffungskosten = 135.000+4.000+6.000 = 145.000 €. Jahresabschreibung = 29.000 €. Juli bis Dezember: 6/12 = 14.500 € Abschreibung." },
  { points: 10, topic: "Rechnungslegung", title: "Forderungsbewertung", task: "Eine Forderung beträgt brutto 23.800 €. Zum Bilanzstichtag werden 30 % Ausfall erwartet. Ermittle die Einzelwertberichtigung und erläutere die Umsatzsteuerbehandlung.", solution: "Nettoforderung = 20.000 €. EWB = 30 % × 20.000 = 6.000 €. Solange die Forderung nur zweifelhaft und nicht uneinbringlich ist, wird die Umsatzsteuer grundsätzlich noch nicht korrigiert." },
  { points: 10, topic: "Rechnungslegung", title: "Vorratsbewertung", task: "Ein Warenbestand hat Anschaffungskosten von 96.000 €. Der beizulegende Wert am Stichtag beträgt 81.000 €. Im Folgejahr steigt der Wert auf 90.000 €. Bestimme Bilanzansatz und spätere Zuschreibung.", solution: "Am Stichtag Ansatz 81.000 € aufgrund des strengen Niederstwertprinzips, Abschreibung 15.000 €. Bei Wertaufholung Zuschreibung auf 90.000 €, also 9.000 €. Die Anschaffungskosten von 96.000 € bleiben Obergrenze." },
  { points: 12, topic: "Rechnungslegung", title: "Latente Steuern", task: "Ein Vermögensgegenstand steht in der Handelsbilanz mit 240.000 €, in der Steuerbilanz mit 190.000 €. Steuersatz 30 %. Bestimme Art und Höhe der latenten Steuer.", solution: "Temporäre Differenz = 50.000 €. HB-Aktivwert > StB-Aktivwert führt grundsätzlich zu passiver latenter Steuer. 50.000 × 30 % = 15.000 €." },
  { points: 12, topic: "Rechnungslegung", title: "RAP und Periodenabgrenzung", task: "Am 1. Oktober werden 24.000 € Versicherungsprämie für zwölf Monate im Voraus gezahlt. Welcher Betrag ist zum 31.12. Aufwand und welcher aktiver RAP?", solution: "Oktober bis Dezember betreffen 3 Monate: Aufwand = 24.000×3/12 = 6.000 €. Die verbleibenden 9 Monate betreffen das Folgejahr: aktiver RAP = 18.000 €." },
  { points: 12, topic: "Rechnungslegung", title: "Gemischter Bilanzierungsfall", task: "Zum 31.12. bestehen: Vorräte AK 50.000 €, Stichtagswert 43.000 €; zweifelhafte Nettoforderung 20.000 € mit 25 % Ausfall; eine notwendige Rückstellung von 30.000 €. Ermittle die drei Bilanzansätze bzw. Korrekturen.", solution: "Vorräte: Ansatz 43.000 €, Abschreibung 7.000 €. Forderung: EWB 5.000 €, verbleibender Nettoansatz 15.000 €. Rückstellung: Passivierung mit notwendigem Erfüllungsbetrag von 30.000 €, sofern keine Abzinsung wegen längerer Laufzeit erforderlich ist." },
  { points: 14, topic: "Rechnungslegung", title: "Dauernde Wertminderung und Zuschreibung", task: "Eine Maschine wurde für 300.000 € angeschafft, Nutzungsdauer 10 Jahre, linear. Nach 3 Jahren beträgt der planmäßige Buchwert 210.000 €. Aufgrund eines technischen Schadens sinkt der beizulegende Wert dauerhaft auf 150.000 €. Ein Jahr später entfällt der Schaden; der Wert beträgt 205.000 €. Ermittle Abschreibung und spätere Zuschreibung.", solution: "Zum ersten Stichtag außerplanmäßige Abschreibung von 210.000 € auf 150.000 €, also 60.000 €. Ein Jahr später wäre der Buchwert ohne außerplanmäßige Abschreibung 180.000 €. Trotz eines Werts von 205.000 € darf nur bis zu den fortgeführten AHK von 180.000 € zugeschrieben werden. Zuschreibung: 30.000 €." },
  { points: 14, topic: "Rechnungslegung", title: "Rückstellung mit Preissteigerung und Abzinsung", task: "Eine Verpflichtung wird voraussichtlich in 3 Jahren erfüllt. Heutige Kosten: 80.000 €. Erwartete Preissteigerung: 2 % p. a. Für die Übung wird ein Abzinsungssatz von 3 % unterstellt. Berechne den erwarteten Erfüllungsbetrag und näherungsweise den Barwert.", solution: "Erfüllungsbetrag in 3 Jahren = 80.000 × 1,02³ ≈ 84.897 €. Barwert = 84.897/1,03³ ≈ 77.700 €. Handelsrechtlich ist der notwendige Erfüllungsbetrag einschließlich erwarteter Kostensteigerungen anzusetzen und bei Restlaufzeit über einem Jahr mit dem maßgeblichen HGB-Zinssatz abzuzinsen." },
  { points: 12, topic: "Rechnungslegung", title: "Entwicklungskosten", task: "Ein Unternehmen hat 40.000 € Forschungskosten und anschließend 120.000 € eindeutig zurechenbare Entwicklungskosten. Prüfe den handelsrechtlichen Ansatz und nenne die wesentliche Folge einer Aktivierung.", solution: "Forschungskosten dürfen nicht aktiviert werden. Für selbst geschaffene immaterielle Vermögensgegenstände des Anlagevermögens besteht für aktivierungsfähige Entwicklungskosten grundsätzlich ein Aktivierungswahlrecht, soweit kein spezielles Ansatzverbot greift. Bei Aktivierung sind insbesondere Ausschüttungsbeschränkungen zu beachten." },
  { points: 14, topic: "Rechnungslegung", title: "Fremdwährungsverbindlichkeit", task: "Eine Verbindlichkeit über 200.000 USD wird bei Entstehung mit 0,92 €/USD erfasst. Am Bilanzstichtag beträgt der Kurs 0,97 €/USD. Restlaufzeit 18 Monate. Ermittle die Wertänderung und erläutere die handelsrechtliche Richtung der Bewertung.", solution: "Erstansatz = 184.000 €. Stichtagswert = 194.000 €. Die Schuld ist um 10.000 € höher; der Verlust ist aufgrund des Imparitätsprinzips zu berücksichtigen. Bei einer Restlaufzeit von mehr als einem Jahr bleiben Realisations- und Imparitätsprinzip maßgeblich." },
  { points: 12, topic: "Rechnungslegung", title: "PWB nach EWB", task: "Nettoforderungen 800.000 €. Davon sind 50.000 € zweifelhaft und bereits mit 40 % einzelwertberichtigt. Das allgemeine Ausfallrisiko der übrigen Forderungen beträgt 1,5 %. Berechne EWB und PWB.", solution: "EWB = 50.000 × 40 % = 20.000 €. Für die PWB werden die bereits einzelwertberichtigten Forderungen aus der Bemessungsgrundlage entfernt: 800.000-50.000 = 750.000 €. PWB = 750.000 × 1,5 % = 11.250 €." },
  { points: 14, topic: "Rechnungslegung", title: "Drohverlust und Vorratsabschreibung", task: "Aus einem schwebenden Absatzgeschäft droht insgesamt ein Verlust von 70.000 €. Eine Wertminderung der dafür vorgesehenen Vorräte erfasst bereits 25.000 €. Welche weitere Bilanzierungsmaßnahme ist erforderlich?", solution: "Zuerst wird die Wertminderung der bilanzierten Vermögensgegenstände berücksichtigt. Der noch nicht erfasste Verpflichtungsüberschuss beträgt 70.000-25.000 = 45.000 €. Dafür ist eine Drohverlustrückstellung von 45.000 € zu bilden." },
  { points: 14, topic: "Investition & Finanzierung", title: "Kapitalwertvergleich zweier Projekte", task: "Projekt A kostet 100.000 € und liefert drei Jahre jeweils 40.000 €. Projekt B kostet 100.000 € und liefert 20.000 €, 45.000 € und 65.000 €. Kalkulationszins 5 %. Vergleiche beide Projekte mit der Kapitalwertmethode.", solution: "A: C0 = -100.000 + 40.000/1,05 + 40.000/1,05² + 40.000/1,05³ ≈ 8.930 €. B: C0 = -100.000 + 20.000/1,05 + 45.000/1,05² + 65.000/1,05³ ≈ 15.470 €. Beide sind absolut vorteilhaft; B ist nach dem höheren Kapitalwert relativ vorzuziehen." },
  { points: 12, topic: "Investition & Finanzierung", title: "Annuität aus Kapitalwert", task: "Eine Investition hat einen Kapitalwert von 25.000 €, Laufzeit 5 Jahre, Kalkulationszins 6 %. Berechne die jährliche Annuität näherungsweise.", solution: "Annuitätenfaktor = 0,06×1,06^5/(1,06^5-1) ≈ 0,2374. Annuität ≈ 25.000×0,2374 = 5.935 € pro Jahr. Da die Annuität positiv ist, ist die Investition vorteilhaft." },
  { points: 14, topic: "Investition & Finanzierung", title: "Kritische Menge", task: "Anlage A: Fixkosten 90.000 €, variable Kosten 12 €/Stück. Anlage B: Fixkosten 150.000 €, variable Kosten 7 €/Stück. Bestimme die kritische Menge und entscheide für 15.000 Stück.", solution: "90.000+12x = 150.000+7x. Daraus 5x = 60.000 und x = 12.000 Stück. Bei 15.000 Stück: A = 270.000 €, B = 255.000 €. Anlage B ist günstiger." },
  { points: 12, topic: "Investition & Finanzierung", title: "Kumulationsmethode Amortisation", task: "Anfangsauszahlung 120.000 €. Rückflüsse: Jahr 1 30.000 €, Jahr 2 35.000 €, Jahr 3 40.000 €, Jahr 4 30.000 €. Bestimme den Amortisationszeitpunkt ohne Abzinsung.", solution: "Kumuliert nach Jahr 1: 30.000 €, nach Jahr 2: 65.000 €, nach Jahr 3: 105.000 €. Es fehlen 15.000 €. Im Jahr 4 kommen 30.000 €, daher werden 15.000/30.000 = 0,5 Jahre benötigt. Amortisationsdauer = 3,5 Jahre." },
  { points: 14, topic: "Investition & Finanzierung", title: "Annuitätendarlehen", task: "Darlehen 200.000 €, Laufzeit 5 Jahre, Zinssatz 6 %. Berechne die konstante Jahresannuität näherungsweise sowie Zins und Tilgung im ersten Jahr.", solution: "Annuitätenfaktor bei 6 % und 5 Jahren ≈ 0,2374. Annuität ≈ 47.480 €. Zins Jahr 1 = 12.000 €. Tilgung Jahr 1 ≈ 35.480 €. Restschuld danach ≈ 164.520 €." },
  { points: 12, topic: "Investition & Finanzierung", title: "Kapitalerhöhung und Bezugsrecht", task: "Eine AG hat 8 Mio. alte Aktien. Es werden 2 Mio. junge Aktien ausgegeben. Alter Börsenkurs 30 €, Bezugskurs 22 €. Ermittle Bezugsverhältnis, rechnerischen Mischkurs und Bezugsrechtswert.", solution: "Bezugsverhältnis = 8:2 = 4:1. Mischkurs = (4×30+1×22)/5 = 28,40 €. Bezugsrechtswert = 30-28,40 = 1,60 €, äquivalent (30-22)/(4+1)." },
  { points: 12, topic: "Investition & Finanzierung", title: "Factoring Entscheidung", task: "Ein Unternehmen verkauft Forderungen von 500.000 € an einen Factor. Sofortauszahlung 90 %, Gebühr 1,5 % des Forderungsbestands. Wie viel Liquidität fließt sofort zu und wie hoch ist die Gebühr? Erläutere zusätzlich den Vorteil echten Factorings.", solution: "Sofortige Liquidität = 500.000×90 % = 450.000 €. Factoringgebühr = 500.000×1,5 % = 7.500 €. Beim echten Factoring übernimmt der Factor zusätzlich das Ausfallrisiko; daneben können Finanzierungs- und Dienstleistungsfunktionen entstehen." },
];


const formulas = [
  { area: "Investition", name: "Kapitalwert", formula: "C₀ = -A₀ + Σ EZÜₜ / (1+i)ᵗ + Lₜ / (1+i)ᵀ", hint: "C₀ > 0 → vorteilhaft" },
  { area: "Investition", name: "Annuität", formula: "a = C₀ × [i(1+i)ⁿ / ((1+i)ⁿ-1)]", hint: "a > 0 → vorteilhaft" },
  { area: "Investition", name: "Interner Zinsfuß", formula: "0 = -A₀ + Σ EZÜₜ / (1+r)ᵗ", hint: "r > i → vorteilhaft" },
  { area: "Investition", name: "Kalk. Abschreibung", formula: "(Anschaffungskosten - Liquidationserlös) / Nutzungsdauer", hint: "Statische Rechnung" },
  { area: "Investition", name: "Ø Kapitalbindung", formula: "(Anschaffungskosten + Liquidationserlös) / 2", hint: "Bei linearem Kapitalabbau" },
  { area: "Investition", name: "Amortisationsdauer", formula: "Anschaffungsauszahlung / Ø Rückfluss", hint: "Rückfluss ≈ Gewinn + Abschreibung" },
  { area: "Finanzierung", name: "Bezugsrecht", formula: "(Börsenkurs alt - Bezugskurs) / (Bezugsverhältnis + 1)", hint: "Schutz vor Verwässerung" },
  { area: "Finanzierung", name: "Lieferantenkredit", formula: "Skonto / (100-Skonto) × 360 / (Zahlungsziel-Skontofrist)", hint: "Als Prozentsatz rechnen" },
  { area: "Bilanzierung", name: "GoF", formula: "Kaufpreis - Buchwert Aktiva + Schulden - stille Reserven + stille Lasten", hint: "Residualgröße" },
  { area: "Bilanzierung", name: "Lineare Abschreibung", formula: "(AHK - Restwert) / Nutzungsdauer", hint: "Im Zugangsjahr monatsgenau" },
];


const tabs = [
  ["home", Home, "Übersicht"], ["learn", Brain, "Karten"], ["quiz", CircleHelp, "Quiz"],
  ["exam", ClipboardCheck, "Klausur"], ["formulas", Calculator, "Formeln"],
  ["stats", BarChart3, "Fortschritt"], ["edit", Plus, "Karten bauen"]
];


export default function KlausurLernApp() {
  const [cards, setCards] = useState(() => {
    const defaults = [...initialCards, ...extraCards, ...calculationCards];
    if (typeof window === "undefined") return defaults;
    try {
      const saved = JSON.parse(localStorage.getItem("klausursprint-cards") || "null");
      if (!Array.isArray(saved)) return defaults;
      const savedById = new Map(saved.map(card => [card.id, card]));
      const mergedDefaults = defaults.map(card => savedById.has(card.id) ? { ...card, ...savedById.get(card.id) } : card);
      const defaultIds = new Set(defaults.map(card => card.id));
      const customCards = saved.filter(card => !defaultIds.has(card.id));
      return [...mergedDefaults, ...customCards];
    } catch {
      return defaults;
    }
  });
  const [mode, setMode] = useState("home");
  const [topic, setTopic] = useState("Alle");
  const [index, setIndex] = useState(0);
  const [showAnswer, setShowAnswer] = useState(false);
  const [correct, setCorrect] = useState(0);
  const [attempts, setAttempts] = useState(0);
  const [streak, setStreak] = useState(0);
  const [bestStreak, setBestStreak] = useState(0);
  const [quizIndex, setQuizIndex] = useState(0);
  const [quizChoice, setQuizChoice] = useState(null);
  const [quizScore, setQuizScore] = useState(0);
  const [examIndex, setExamIndex] = useState(0);
  const [examSolution, setExamSolution] = useState(false);
  const [earnedPoints, setEarnedPoints] = useState(0);
  const [examMinutes, setExamMinutes] = useState(75);
  const [timerRunning, setTimerRunning] = useState(false);
  const [search, setSearch] = useState("");
  const [question, setQuestion] = useState("");
  const [answer, setAnswer] = useState("");
  const [newTopic, setNewTopic] = useState("Investition & Finanzierung");
  useEffect(() => {
    if (!timerRunning || examMinutes <= 0) return;
    const timer = setInterval(() => setExamMinutes(v => Math.max(0, v - 1)), 60000);
    return () => clearInterval(timer);
  }, [timerRunning, examMinutes]);
  const cardMatchesTopic = (card, selectedTopic) => {
    if (selectedTopic === "Alle") return true;
    if (selectedTopic === "Investition & Finanzierung") {
      return ["Investition & Finanzierung", "Investition", "Finanzierung"].includes(card.topic);
    }
    if (selectedTopic === "Rechnungslegung") {
      return ["Rechnungslegung", "Bilanzierung"].includes(card.topic);
    }
    return card.topic === selectedTopic;
  };
  const filteredCards = useMemo(() => cards.filter(c =>
    cardMatchesTopic(c, topic) &&
    (c.q.toLowerCase().includes(search.toLowerCase()) || c.a.toLowerCase().includes(search.toLowerCase()))
  ), [cards, topic, search]);


  const current = filteredCards.length ? filteredCards[index % filteredCards.length] : null;
  const due = cards.filter(c => c.box < 3).length;
  const mastered = cards.filter(c => c.box === 3).length;
  const accuracy = attempts ? Math.round(correct / attempts * 100) : 0;
  const topicGroups = [
    { topic: "Investition & Finanzierung", matches: c => ["Investition & Finanzierung", "Investition", "Finanzierung"].includes(c.topic) },
    { topic: "Rechnungslegung", matches: c => ["Rechnungslegung", "Bilanzierung"].includes(c.topic) }
  ];
  const topicStats = topicGroups.map(group => {
    const all = cards.filter(group.matches);
    const done = all.filter(c => c.box === 3).length;
    return { topic: group.topic, all: all.length, done, pct: all.length ? Math.round(done / all.length * 100) : 0 };
  });


  const grade = known => {
    setAttempts(v => v + 1);
    if (known) {
      setCorrect(v => v + 1); setStreak(v => { const n = v + 1; setBestStreak(b => Math.max(b, n)); return n; });
    } else setStreak(0);
    setCards(prev => prev.map(c => c.id === current.id ? { ...c, box: known ? Math.min(3, c.box + 1) : 1 } : c));
    setShowAnswer(false); setIndex(v => v + 1);
  };

  const answerQuiz = choice => {
    if (quizChoice !== null) return;
    setQuizChoice(choice);
    if (choice === multipleChoice[quizIndex].correct) setQuizScore(v => v + 1);
  };


  const nextQuiz = () => { setQuizChoice(null); setQuizIndex(v => (v + 1) % multipleChoice.length); };
  const addCard = () => {
    if (!question.trim() || !answer.trim()) return;
    setCards(v => [...v, { id: Date.now(), topic: newTopic, level: "Eigene", q: question.trim(), a: answer.trim(), box: 1 }]);
    setQuestion(""); setAnswer("");
  };

  const jumpTo = next => { setMode(next); setShowAnswer(false); setSearch(""); setIndex(0); };
  return (
    <div className="min-h-screen bg-[#070b18] text-white">
      <div className="mx-auto max-w-7xl px-4 py-5 md:px-7 md:py-7">
        <header className="mb-6 flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
          <div>
            <div className="mb-1 flex items-center gap-2 text-indigo-300"><GraduationCap size={22}/><span className="font-bold tracking-wide">KLAUSURSPRINT</span></div>
            <h1 className="text-3xl font-black tracking-tight md:text-5xl">Fit für Montag.</h1>
            <p className="mt-1 text-slate-400">Investition · Finanzierung · HGB-Bilanzierung</p>
          </div>
          <div className="flex flex-wrap gap-2">
            <div className="rounded-xl border border-slate-800 bg-slate-900 px-4 py-2"><span className="text-xs text-slate-400">Serie</span><div className="flex items-center gap-1 font-bold text-orange-400"><Flame size={17}/>{streak}</div></div>
            <div className="rounded-xl border border-slate-800 bg-slate-900 px-4 py-2"><span className="text-xs text-slate-400">Beherrscht</span><div className="font-bold text-emerald-400">{mastered}/{cards.length}</div></div>
            <div className="rounded-xl border border-slate-800 bg-slate-900 px-4 py-2"><span className="text-xs text-slate-400">Trefferquote</span><div className="font-bold text-indigo-300">{accuracy}%</div></div>
          </div>
        </header>

        <nav className="mb-7 flex gap-2 overflow-x-auto rounded-2xl border border-slate-800 bg-slate-900/70 p-2">
          {tabs.map(([id, Icon, label]) => <button key={id} onClick={() => jumpTo(id)} className={`flex shrink-0 items-center gap-2 rounded-xl px-3 py-2 text-sm font-semibold transition ${mode === id ? "bg-indigo-500 text-white" : "text-slate-400 hover:bg-slate-800 hover:text-white"}`}><Icon size={17}/>{label}</button>)}
        </nav>


        {mode === "home" && <div className="space-y-5">
          <Card className="overflow-hidden border-indigo-500/30 bg-gradient-to-br from-indigo-600 to-violet-800 text-white"><CardContent className="grid gap-6 p-7 md:grid-cols-[1.4fr_.6fr] md:items-center">
            <div><div className="mb-3 inline-flex items-center gap-2 rounded-full bg-white/10 px-3 py-1 text-sm"><Sparkles size={15}/>Dein Klausur-Cockpit</div><h2 className="text-3xl font-black">Heute: erst Lücken schließen, dann Prüfung simulieren.</h2><p className="mt-3 max-w-2xl text-indigo-100">Arbeite zuerst die {due} offenen Karten durch. Danach warten Multiple Choice und {examTasks.length} klausurnahe Aufgaben.</p><div className="mt-5 flex flex-wrap gap-3"><Button onClick={() => jumpTo("learn")} className="bg-white text-indigo-800 hover:bg-indigo-50">Lernrunde starten <ChevronRight className="ml-2" size={18}/></Button><Button onClick={() => jumpTo("exam")} className="bg-indigo-950/40 text-white hover:bg-indigo-950/60">75-Minuten-Modus</Button></div></div>
            <div className="mx-auto flex h-40 w-40 items-center justify-center rounded-full border-[14px] border-white/20 bg-white/10"><div className="text-center"><div className="text-4xl font-black">{Math.round(mastered/cards.length*100)}%</div><div className="text-xs text-indigo-100">gemeistert</div></div></div>
          </CardContent></Card>


          <div className="grid gap-4 md:grid-cols-3">
            {topicStats.map((s, i) => <Card key={s.topic} className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><div className="flex items-center justify-between"><div className={`rounded-xl p-2 ${i===0?"bg-blue-500/15 text-blue-400":i===1?"bg-amber-500/15 text-amber-400":"bg-emerald-500/15 text-emerald-400"}`}><Layers3/></div><span className="text-sm text-slate-500">{s.done}/{s.all}</span></div><h3 className="mt-4 text-xl font-bold">{s.topic}</h3><div className="mt-3 h-2 overflow-hidden rounded-full bg-slate-800"><div className="h-full rounded-full bg-indigo-500" style={{width:`${s.pct}%`}}/></div><Button variant="ghost" onClick={() => {setTopic(s.topic); jumpTo("learn")}} className="mt-3 w-full text-slate-300 hover:bg-slate-800 hover:text-white">Thema lernen</Button></CardContent></Card>)}
          </div>


          <div className="grid gap-4 md:grid-cols-3">
            <ActionCard icon={Brain} title="Lernkarten" text="Definitionen, Formeln und Prüfungsschemata im 3-Stufen-System." action="Karten lernen" onClick={() => jumpTo("learn")}/>
            <ActionCard icon={CircleHelp} title="110 Quizfragen" text="110 Multiple-Choice-Fragen mit sofortigem Feedback und kurzer Begründung." action="Quiz starten" onClick={() => jumpTo("quiz")}/>
            <ActionCard icon={ClipboardCheck} title="Klausurmodus" text="75 Minuten, Aufgaben nach Themen, Punkte und Musterlösungen." action="Simulation öffnen" onClick={() => jumpTo("exam")}/>
          </div>
        </div>}

        {mode === "learn" && <div className="grid gap-5 lg:grid-cols-[240px_1fr]">
          <aside className="space-y-3"><p className="text-xs font-bold uppercase tracking-widest text-slate-500">Themenfilter</p>{["Alle","Investition & Finanzierung","Rechnungslegung"].map(t => <button key={t} onClick={() => {setTopic(t);setIndex(0);setShowAnswer(false)}} className={`w-full rounded-xl px-4 py-3 text-left font-semibold ${topic===t?"bg-indigo-500":"bg-slate-900 text-slate-400 hover:bg-slate-800"}`}>{t}</button>)}<div className="relative mt-4"><Search className="absolute left-3 top-3 text-slate-500" size={17}/><input value={search} onChange={e=>{setSearch(e.target.value);setIndex(0)}} placeholder="Karten suchen" className="w-full rounded-xl border border-slate-800 bg-slate-900 py-3 pl-10 pr-3 text-sm outline-none focus:border-indigo-500"/></div></aside>
          <div>{current ? <><div className="mb-3 flex flex-wrap items-center justify-between gap-2 text-sm text-slate-400"><span>Karte {(index % filteredCards.length)+1} von {filteredCards.length}</span><div className="flex gap-2"><span className="rounded-full bg-indigo-500/15 px-3 py-1 text-indigo-300">{current.topic}</span><span className="rounded-full bg-slate-800 px-3 py-1">Stufe {current.box}/3</span></div></div>
          <AnimatePresence mode="wait"><motion.div key={current.id+String(showAnswer)} initial={{opacity:0,y:12}} animate={{opacity:1,y:0}} exit={{opacity:0,y:-12}}><Card className="min-h-[380px] border-slate-700 bg-slate-900 text-white"><CardContent className="flex min-h-[380px] flex-col items-center justify-center p-8 text-center"><span className="mb-5 text-xs font-black uppercase tracking-[.25em] text-indigo-400">{showAnswer?"Musterantwort":"Aktive Abfrage"}</span><p className="max-w-3xl text-2xl font-bold leading-relaxed md:text-3xl">{showAnswer?current.a:current.q}</p></CardContent></Card></motion.div></AnimatePresence>
          {!showAnswer?<Button onClick={()=>setShowAnswer(true)} className="mt-4 w-full bg-indigo-500 py-6 text-base hover:bg-indigo-400">Antwort aufdecken</Button>:<div className="mt-4 grid grid-cols-2 gap-3"><Button onClick={()=>grade(false)} className="bg-rose-500 py-6 hover:bg-rose-400"><RotateCcw className="mr-2"/>Nochmal lernen</Button><Button onClick={()=>grade(true)} className="bg-emerald-500 py-6 hover:bg-emerald-400"><CheckCircle2 className="mr-2"/>Sicher gewusst</Button></div>}</>:<Empty text="Keine Karte passt zum Filter."/>}</div>
        </div>}

        {mode === "quiz" && <div className="mx-auto max-w-3xl"><div className="mb-4 flex items-center justify-between"><div><p className="text-sm text-slate-400">Frage {quizIndex+1}/{multipleChoice.length}</p><h2 className="text-2xl font-black">Multiple-Choice-Sprint</h2></div><div className="rounded-xl bg-indigo-500/15 px-4 py-2 font-bold text-indigo-300">{quizScore} Punkte</div></div>
          <Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-6 md:p-8"><span className="rounded-full bg-slate-800 px-3 py-1 text-sm text-slate-300">{multipleChoice[quizIndex].topic}</span><p className="my-6 text-2xl font-bold leading-relaxed">{multipleChoice[quizIndex].q}</p><div className="space-y-3">{multipleChoice[quizIndex].options.map((o,i)=>{const chosen=quizChoice===i, right=i===multipleChoice[quizIndex].correct;return <button key={o} onClick={()=>answerQuiz(i)} className={`flex w-full items-center gap-3 rounded-xl border p-4 text-left transition ${quizChoice!==null&&right?"border-emerald-500 bg-emerald-500/10":chosen?"border-rose-500 bg-rose-500/10":"border-slate-700 bg-slate-950 hover:border-indigo-500"}`}><span className="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-slate-800 font-bold">{String.fromCharCode(65+i)}</span><span>{o}</span>{quizChoice!==null&&right&&<CheckCircle2 className="ml-auto text-emerald-400"/>}{chosen&&!right&&<XCircle className="ml-auto text-rose-400"/>}</button>})}</div>{quizChoice!==null&&<div className="mt-5 rounded-xl bg-slate-800 p-4 text-slate-200"><b>Erklärung:</b> {multipleChoice[quizIndex].explanation}<Button onClick={nextQuiz} className="mt-4 w-full bg-indigo-500">Nächste Frage</Button></div>}</CardContent></Card>
        </div>}


        {mode === "exam" && <div className="grid gap-5 lg:grid-cols-[1fr_280px]"><div><div className="mb-4 flex flex-wrap items-center justify-between gap-3"><div><p className="text-sm text-slate-400">Aufgabe {examIndex+1}/{examTasks.length}</p><h2 className="text-2xl font-black">Klausursimulation</h2></div><div className="flex items-center gap-2 rounded-xl bg-slate-900 px-4 py-2"><AlarmClock className={examMinutes<15?"text-rose-400":"text-indigo-400"}/><span className="text-xl font-black">{examMinutes}:00</span></div></div>
          <Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-6 md:p-8"><div className="flex flex-wrap items-center justify-between gap-2"><span className="rounded-full bg-indigo-500/15 px-3 py-1 text-indigo-300">{examTasks[examIndex].topic}</span><span className="font-bold text-amber-400">{examTasks[examIndex].points} Punkte</span></div><h3 className="mt-6 text-2xl font-black">{examTasks[examIndex].title}</h3><p className="mt-4 whitespace-pre-line text-lg leading-8 text-slate-200">{examTasks[examIndex].task}</p><textarea rows={7} placeholder="Rechenweg und Antwort hier notieren …" className="mt-6 w-full resize-none rounded-xl border border-slate-700 bg-slate-950 p-4 outline-none focus:border-indigo-500"/><Button onClick={()=>setExamSolution(v=>!v)} className="mt-3 w-full bg-indigo-500">{examSolution?"Musterlösung ausblenden":"Musterlösung anzeigen"}</Button>{examSolution&&<div className="mt-4 rounded-xl border border-emerald-500/30 bg-emerald-500/10 p-5 leading-7 text-emerald-50"><b>Musterlösung:</b><br/>{examTasks[examIndex].solution}<div className="mt-4 flex gap-2"><Button onClick={()=>{setEarnedPoints(v=>v+examTasks[examIndex].points);setExamSolution(false);setExamIndex(v=>(v+1)%examTasks.length)}} className="flex-1 bg-emerald-500">Volle Punkte</Button><Button onClick={()=>{setExamSolution(false);setExamIndex(v=>(v+1)%examTasks.length)}} className="flex-1 bg-slate-700">Noch üben</Button></div></div>}</CardContent></Card></div>
          <aside className="space-y-4"><Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><h3 className="font-bold">Prüfungssteuerung</h3><Button onClick={()=>setTimerRunning(v=>!v)} className={`mt-3 w-full ${timerRunning?"bg-rose-500":"bg-indigo-500"}`}>{timerRunning?"Timer pausieren":"75 Min. starten"}</Button><Button onClick={()=>{setExamMinutes(75);setTimerRunning(false);setEarnedPoints(0);setExamIndex(0)}} variant="outline" className="mt-2 w-full border-slate-700 bg-transparent text-white">Zurücksetzen</Button></CardContent></Card><Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><p className="text-sm text-slate-400">Erreichte Punkte</p><p className="mt-1 text-4xl font-black text-amber-400">{earnedPoints}</p><p className="mt-2 text-xs text-slate-500">Bewerte dich erst nach vollständigem Rechenweg.</p></CardContent></Card><div className="space-y-2">{examTasks.map((x,i)=><button key={x.title} onClick={()=>{setExamIndex(i);setExamSolution(false)}} className={`w-full rounded-xl p-3 text-left text-sm ${i===examIndex?"bg-indigo-500":"bg-slate-900 text-slate-400"}`}>{i+1}. {x.title} · {x.points} P</button>)}</div></aside>
        </div>}


        {mode === "formulas" && <div><div className="mb-5"><h2 className="text-3xl font-black">Formelwerk</h2><p className="text-slate-400">Die wichtigsten Rechenanker kompakt an einem Ort.</p></div><div className="grid gap-4 md:grid-cols-2">{formulas.map(f=><Card key={f.name} className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><div className="flex items-center justify-between"><span className="text-sm font-bold text-indigo-400">{f.area}</span><Calculator size={18} className="text-slate-500"/></div><h3 className="mt-3 text-xl font-bold">{f.name}</h3><div className="my-4 overflow-x-auto rounded-xl bg-slate-950 p-4 font-mono text-indigo-200">{f.formula}</div><p className="text-sm text-slate-400">{f.hint}</p></CardContent></Card>)}</div></div>}


        {mode === "stats" && <div><h2 className="text-3xl font-black">Dein Fortschritt</h2><p className="mb-5 text-slate-400">Was sitzt schon, wo liegen noch Lücken?</p><div className="grid gap-4 md:grid-cols-4"><Metric icon={Target} label="Trefferquote" value={`${accuracy}%`}/><Metric icon={Trophy} label="Beste Serie" value={bestStreak}/><Metric icon={CheckCircle2} label="Beherrscht" value={mastered}/><Metric icon={Flame} label="Aktuelle Serie" value={streak}/></div><Card className="mt-5 border-slate-800 bg-slate-900 text-white"><CardContent className="p-6"><h3 className="mb-5 text-xl font-bold">Themenabdeckung</h3><div className="space-y-5">{topicStats.map(s=><div key={s.topic}><div className="mb-2 flex justify-between"><span className="font-semibold">{s.topic}</span><span className="text-slate-400">{s.done}/{s.all} Karten</span></div><div className="h-3 overflow-hidden rounded-full bg-slate-800"><motion.div initial={{width:0}} animate={{width:`${s.pct}%`}} className="h-full rounded-full bg-gradient-to-r from-indigo-500 to-violet-400"/></div></div>)}</div></CardContent></Card></div>}


        {mode === "edit" && <div className="grid gap-5 lg:grid-cols-[380px_1fr]"><Card className="h-fit border-slate-800 bg-slate-900 text-white"><CardContent className="p-6"><h2 className="text-xl font-bold">Eigene Karte erstellen</h2><select value={newTopic} onChange={e=>setNewTopic(e.target.value)} className="mt-5 w-full rounded-xl border border-slate-700 bg-slate-950 p-3">{["Investition","Finanzierung","Bilanzierung"].map(t=><option key={t}>{t}</option>)}</select><input value={question} onChange={e=>setQuestion(e.target.value)} placeholder="Frage oder Begriff" className="mt-3 w-full rounded-xl border border-slate-700 bg-slate-950 p-3 outline-none focus:border-indigo-500"/><textarea value={answer} onChange={e=>setAnswer(e.target.value)} placeholder="Musterantwort" rows={6} className="mt-3 w-full resize-none rounded-xl border border-slate-700 bg-slate-950 p-3 outline-none focus:border-indigo-500"/><Button onClick={addCard} className="mt-3 w-full bg-indigo-500"><Plus className="mr-2"/>Karte hinzufügen</Button></CardContent></Card><div><div className="mb-3 flex items-center justify-between"><h2 className="text-xl font-bold">Kartensammlung ({cards.length})</h2></div><div className="max-h-[700px] space-y-3 overflow-y-auto pr-2">{cards.map(c=><Card key={c.id} className="border-slate-800 bg-slate-900 text-white"><CardContent className="flex items-start justify-between gap-4 p-4"><div><div className="mb-2 flex gap-2"><span className="rounded-full bg-indigo-500/15 px-2 py-1 text-xs text-indigo-300">{c.topic}</span><span className="rounded-full bg-slate-800 px-2 py-1 text-xs text-slate-400">Stufe {c.box}</span></div><p className="font-bold">{c.q}</p><p className="mt-1 text-sm leading-6 text-slate-400">{c.a}</p></div><button onClick={()=>setCards(v=>v.filter(x=>x.id!==c.id))} className="shrink-0 text-slate-600 hover:text-rose-400"><Trash2 size={18}/></button></CardContent></Card>)}</div></div></div>}
      </div>
    </div>
  );
}

function ActionCard({icon:Icon,title,text,action,onClick}){return <Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><Icon className="text-indigo-400"/><h3 className="mt-4 text-xl font-bold">{title}</h3><p className="mt-2 min-h-12 text-sm leading-6 text-slate-400">{text}</p><Button onClick={onClick} variant="ghost" className="mt-3 w-full bg-slate-800 text-white hover:bg-slate-700">{action}</Button></CardContent></Card>}
function Metric({icon:Icon,label,value}){return <Card className="border-slate-800 bg-slate-900 text-white"><CardContent className="p-5"><Icon className="text-indigo-400"/><p className="mt-4 text-sm text-slate-400">{label}</p><p className="text-3xl font-black">{value}</p></CardContent></Card>}
function Empty({text}){return <div className="rounded-2xl border border-dashed border-slate-700 p-12 text-center text-slate-500">{text}</div>}
