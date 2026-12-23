Inline Documentation
====================

Register reference can be inserted inline into any reStructuredText document
using the directives described in this page.
Inline register reference is useful if you do not want to rely on the dynamic
HTML-generated register reference, and instead want to have all the register
reference be included within the Sphinx-doc project. This is especially useful
if the desired output is PDF.

.. rst:directive:: .. rdl:docnode:: path

    Inserts the full documentation for the register model node referenced by ``path``.

    For registers, this includes a table of the register's fields. Each field's
    identifier in the table links to the field's description below the table.
    Cross-references to a field link to its description, or to its row in the
    table if it has no description.
    Hovering over a field's access type (such as ``rw`` or ``woclr``) shows an
    explanation of it.

    .. rubric:: Options

    .. rst:directive:option:: wrap-section:

        If set, wraps the content in a section heading.
        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_wrap_section` setting.

    .. rst:directive:option:: no-wrap-section:

        If set, suppresses creation of a section heading. This is useful if you
        want to provide your own section heading fot this docnode.

        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_wrap_section` setting.

    .. rst:directive:option:: reset-column:

        If set, shows the "Reset" column in register field tables.
        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_reset_column` setting.

    .. rst:directive:option:: no-reset-column:

        If set, hides the "Reset" column in register field tables.
        This is useful if the register model does not specify reset values.

        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_reset_column` setting.

    .. rst:directive:option:: link-to:

        Overrides the link taret preference.

        "html"
            Link to PeakRDL-HTML output
        "doc"
            Link to an inline documentation reference, if it exists.


.. rst:directive:: .. rdl:doctree:: path

    Similar to the :rst:dir:`rdl:docnode` directive, except that this will also
    generate all child docnodes recursively.

    .. rubric:: Options

    .. rst:directive:option:: reset-column:

        If set, shows the "Reset" column in register field tables.
        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_reset_column` setting.

    .. rst:directive:option:: no-reset-column:

        If set, hides the "Reset" column in register field tables.
        This is useful if the register model does not specify reset values.

        If this option is not specified, behavior is determined by the
        :confval:`peakrdl_doc_reset_column` setting.

    .. rst:directive:option:: link-to:

        Overrides the link taret preference.

        "html"
            Link to PeakRDL-HTML output
        "doc"
            Link to an inline documentation reference, if it exists.
