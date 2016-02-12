Researchers: Prof. Robert Brunner, Kefu Zhu, Andrew Mehrmann

## Motivation

Organizations who wish to distribute textual information can only do so if they follow copyright law. For example, an entity who has legally purchased The New York Times may not redistribute the text in its full form. To get around this, they release metadata about the articles including their *n*-grams. However, it seems that nobody is really sure how high *n* can be before it violates copyright law. In other words, if one can easily reconstruct the document from the metadata, then *n* is too high to be safe in terms of the law.

The broad question is : **For what value of *n* can we reconstruct documents of a given length**. We have already achieved positive results reconstructing sentences from bi-grams, but we suspect that as documents get longer, the value that *n* will need to be will get higher. In the paper by the Xerox people (Reconstructing Textual Documents from *n*-grams, link below), they outline this issue and give some great examples. Knowing how much information is too much to redistribute can help organizations protect themselves from infractions as well as potentially open the door for larger chunks of copyrighted text to be freely available. 

## Goals

* Explore the specifics of copyright law as it relates to redistribution of *n*-grams
* Devise an algorithm or method for reconstructing documents from their *n*-grams
* Explore how the minimum necessary value of *n* changes with document length

## Additional Considerations

* What happens when stop words are removed?
* Does language matter?

## Background

[A paper from Xerox](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=P-md_yYAAAAJ&citation_for_view=P-md_yYAAAAJ:KlAtU1dfN6UC)

[Their Patent Application](http://www.freepatentsonline.com/9201980.html)

[Some Legal Info](http://copyrightuser.org/topics/text-and-data-mining/)