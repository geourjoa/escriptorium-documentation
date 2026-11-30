---
title: Search in eScriptorium
summary: About the search feature in eScriptorium.
authors:
    - Alix Chagué
date: 2023-04-19
---

# Search in eScriptorium

## Activate search

By default, search is deactivated on eScriptorium. This is because the feature relies on [ElasticSearch](https://www.elastic.co/fr/elasticsearch/), which may not be compatible with every set up. It is up to the administrator of the server to decide whether or not to activate search on the application.

If you run eScriptorium on your own machine and want to activate the search feature, you can take a look at the corresponding [developer documentation](https://gitlab.com/scripta/escriptorium/-/wikis/Environment-variables#search-with-elasticsearch-).

When search is activated, it appears as a search bar in the middle of the navigation bar, at the top of the page. The search bar includes different options depending on the page.  

!!! Note "Two interfaces"
    The description above is that of the **legacy interface**. In the new interface (see [Two interfaces](index.md#two-interfaces)), there is no search bar in the navigation bar. Search is reached from:

    - the "Search" button of the global navigation bar (with the eScriptorium logo), which opens a menu with "Search" (`{base_url}/search/`) and "Find and Replace" (`{base_url}/find-replace/`), a search across all your projects;
    - the "Search Project" panel in the side bar of a project page;
    - the "Search Document" panel in the side bar of a document page.

    Each panel is titled "Search Text in Project" or "Search Text in Document", and has a "Text to search" field and a "Search" button. These entries only appear if search is activated on the instance.

## Search scope

A search query can be performed in all the projects at once, or inside only one project, or, within a document, on a specific [transcription version](transcribe.md#transcription-versions).

On the home page and on the "My Project", the scope of the search will be, by default, set to "all projects", as mentioned in the search hint.

![image: Screenshot of the Search menu of the navigation bar](img/search/search_homepage.png "In the new interface, the Search menu of the navigation bar opens the search page or Find and Replace.")

![image: Screenshot of the search page](img/search/search_myprojects.png "On the search page, the scope is all the projects unless you pick one in the drop-down menu.")

On a project's dashboard, the scope of the search will be, by default, set to the current project, as mentioned in the search hint.

![image: Screenshot of the Search Project panel on a project dashboard](img/search/search_project2.png "On a project dashboard, the Search Project panel searches the current project.")

On a document's dashboard, the "Search Document" panel searches the text of the current document, in all its [transcription versions](transcribe.md#transcription-versions). On the results page, click on the name of a transcription version, shown in parentheses under a result, to narrow the search down to that version: a message above the results reminds you of the document and of the transcription version in use.

![image: Searching a document, then restricting the results to one transcription version](img/search/search_document_tlevels.gif "From a document dashboard, search the document, then click on the name of a transcription version in the results to restrict the search to it.")

The results of the query will be displayed as a list of text extracts along with the corresponding line of text.  

![image: Screenshot of the search result page](img/search/search_results.png "The results of the query are displayed along with the corresponding image snippet.")

## Using search

To use the search feature, type your query in the search bar and click on the magnifying glass. You will be taken to a new page displaying the results as a table:

- the first column shows the text contained in the matched line (the exact match is highlighted), as well as some context: the document, the transcription version, the document part and the line number. In some case, this column also shows the content of the previous line;
- the image corresponding to the line that matched the query;
- a button to go to the document part that contained the line matching the query.

![image: Starting a query from eScriptorium homepage, using the search bar](img/search/query_from_search_bar.gif "Search can be started from anywhere on the application. The results show the text of the line, the image of the line, the section of the text that matched the query and the corresponding document and transcription version. You can go to the corresponding document from the result page.")

It is possible to filter the results by projects using the drop down menu at the top of the page. You can also modify the query by changing the text in the search bar. To apply the filter or update the query string, simply click on the "search" button.

## Search syntax

- Terms **without quotation marks** are searched with fuzzy matching: small spelling differences and textual variations are accepted.
- Terms **between quotation marks** (`"..."`) are searched as an exact phrase: the words must appear together, in this order.
- You can mix both in the same query. Every part must match: for example, `"Royal canin" food` returns the lines matching the exact expression "Royal canin" and a fuzzy match of "food". The search hint of the search form reminds you that surrounding one or more terms with quotation marks deactivates fuzziness.

## Fuzzy matches

Results will contain exact matches, fuzzy matches or contextual matches (the terms are found in the previous or next line).  

Fuzzy matches include different cases, but also textual variations ("testaments" is a match to the "testament" query). Currently, it is not possible to tune how strict the fuzzy matching should be.  

Contextual matches are lines whose context (previous or next line) contain the query.  

![image: Illustration of the different types of results](img/search/search_results_anot.png "The query morning returns a fuzzy match (MORHINE, a recognition error) and contextual matches, where the term is found in the previous or next line.")

!!! Tips
    Using `"` allows you to search for an exact expression. `Royal canin` will return all the lines matching "royal" or "canin", whereas `"Royal canin"` will return the lines matching the expression.

## Indexation delays

A transcription is not immediately available to search since it needs to be indexed by ElasticSearch. For this reason, you shouldn't expect the query to return anything if you have just uploaded your transcription or applied a transcription model.

## Find and replace

The "Find & Replace" page (`{base_url}/find-replace/`) lets you look for a text in your transcriptions and, optionally, replace it. In the legacy interface, click on the "Find & Replace" button next to the search button of the navigation bar; in the new interface, use the "Find and Replace" entry of the "Search" menu of the global navigation bar (with the eScriptorium logo).

Unlike the search above, find and replace does not rely on ElasticSearch: it queries the database directly, so lines are available immediately after being edited. However, its entry points are hidden when search is deactivated on the instance.

The form contains:

- a mode: "Word by word" (default) or "Regular expression". In "Word by word" mode, the text to find is split on spaces and each word is searched separately. In "Regular expression" mode, the text to find (and the replacement, which can refer to groups) must be a valid regular expression, otherwise the form shows an error;
- "Text to find";
- "Text to replace" (optional);
- a project drop-down menu ("All projects" by default).

The scope can be narrowed down to one project, one document, one transcription layer, or one image, using the project drop-down menu or the "Filter results by this part" link on each result. Results are displayed as lines with their image, 5 per page, and with the replacement previewed when a replacement text is entered.

To replace, fill "Text to replace", click on "Find" to preview the changes, then on "Replace all". The replacement is run in the background on all the matching lines of the selected scope.

!!! Warning
    Replacing text requires selecting a single project: if a replacement text is entered while "All projects" is selected, the request is refused ("You cannot find and replace text across multiple projects at once, please pick a single project before submitting your request."). The replacement is applied to every matching line of the scope, not only to the displayed page of results; check the preview carefully.
