Content Security Policy
=======================

GLPI sends a `Content Security Policy (CSP) <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP>`_ header with its HTML responses.
This policy tells the browser to refuse to execute any script that GLPI did not explicitly allow.
It is a strong protection against cross-site scripting (XSS) attacks: even if an attacker manages to inject some HTML into a page, the injected scripts will not run.

Some patterns that plugins commonly use are blocked by this policy too (inline ``<script>`` tags without a nonce, ``onclick="..."`` attributes, ``javascript:`` URLs, ...).
This page explains how to make a plugin compatible with the CSP.

Availability and plugins compatibility
--------------------------------------

GLPI 11.0 / GLPI 12.0
^^^^^^^^^^^^^^^^^^^^^

.. versionadded:: 11.0.15
.. versionadded:: 12.0.4

On GLPI 11.0 / 12.0, the CSP is only enabled when **all the active plugins** declare that they are compatible with it.
As soon as one active plugin does not declare its compatibility, the CSP is disabled for the whole instance.

GLPI 13.0
^^^^^^^^^

Starting with GLPI 13.0, the CSP is **always enforced**, regardless of the active plugins.
The ``csp_compliant`` entry is not used anymore, and code that does not follow the rules described on this page will not work.

Plugins must therefore be migrated on GLPI 11.0 / 12.0 first; the same code will then work on GLPI 13.0.

Declaring compatibility
^^^^^^^^^^^^^^^^^^^^^^^

Once your plugin follows all the rules described below, declare its compatibility by adding a ``csp_compliant`` entry to the array returned by its ``plugin_version_<plugin>()`` function (see :doc:`requirements`):

.. code-block:: php

   <?php

   function plugin_version_myplugin() {
      return [
         ...
         'csp_compliant' => true,
      ];
   }

The value must be strictly ``true``; any other value (or a missing entry) means that the plugin is not compatible.

The policy
----------

The header sent by GLPI is the following (the nonce is a random value, generated for each page):

.. code-block:: text

   Content-Security-Policy: base-uri 'self'; script-src 'nonce-<random value>' 'unsafe-eval'; object-src 'none'; worker-src 'self' blob:

It has the following consequences:

* ``script-src 'nonce-...'``: a ``<script>`` tag (inline or with a ``src`` attribute, whatever its origin) is only executed if it carries a ``nonce`` attribute containing the nonce of the page.
  Inline event handlers (``onclick``, ``onchange``, ...) and ``javascript:`` URLs are always blocked, as they cannot carry a nonce.
* ``'unsafe-eval'``: ``eval()`` and ``new Function()`` are still allowed, as some libraries rely on them. This support may be removed in a future GLPI version, as soon as our dependencies will not use these features anymore.
* ``object-src 'none'``: ``<object>`` and ``<embed>`` elements are blocked.
* ``base-uri 'self'``: a ``<base>`` element can only target GLPI itself.
* ``worker-src 'self' blob:``: workers can only be loaded from GLPI itself or from ``blob:`` URLs.

The policy only restricts scripts: styles, images, fonts and frames are not affected.

Inline scripts
--------------

Every ``<script>`` tag must have a ``nonce`` attribute containing the nonce of the page.

PHP
^^^

The ``Html::scriptBlock()`` and ``Html::script()`` methods add the nonce automatically.
Use them instead of writing ``<script>`` tags by hand.

.. code-block:: diff

   - echo '<script type="text/javascript">';
   - echo '    $("#my_element").on("click", () => { ... });';
   - echo '</script>';
   + echo Html::scriptBlock('$("#my_element").on("click", () => { ... });');

   - echo '<script src="' . $url . '"></script>';
   + echo Html::script($url);

``Html::scriptBlock()`` accepts a second parameter to produce a module or an import map:

.. code-block:: php

   <?php

   use Glpi\Application\View\ScriptType;

   echo Html::scriptBlock(
       'import("/plugins/myplugin/js/modules/MyModule.js").then((m) => { ... });',
       ScriptType::Module
   );

.. note::

   ``Html::scriptBlock()`` no longer wraps the script in ``//<![CDATA[ ... //]]>`` comments.

Twig
^^^^

In Twig templates, use the ``csp_nonce()`` function:

.. code-block:: diff

   - <script>
   + <script nonce="{{ csp_nonce() }}">
         $(() => { ... });
     </script>

   - <script type="module">
   + <script nonce="{{ csp_nonce() }}" type="module">
         import('/plugins/myplugin/js/modules/MyModule.js').then((m) => { ... });
     </script>

   - <script src="{{ path('/plugins/myplugin/js/lib.js') }}"></script>
   + <script nonce="{{ csp_nonce() }}" src="{{ path('/plugins/myplugin/js/lib.js') }}"></script>

``csp_nonce()`` returns an empty string when the CSP is disabled, so the templates work in both cases.

Files declared through the ``add_javascript`` and ``add_javascript_module`` hooks (see :doc:`hooks`) are loaded by GLPI, which adds the nonce itself: nothing has to be changed for them.

JavaScript
^^^^^^^^^^

When the CSP is enabled, the nonce of the page is available in JavaScript in ``CFG_GLPI.csp_nonce``.
It must be set on any ``<script>`` element created dynamically:

.. code-block:: javascript

   const script = document.createElement('script');
   script.src = '/plugins/myplugin/js/lib.js';
   if (CFG_GLPI.csp_nonce) {
       script.nonce = CFG_GLPI.csp_nonce;
   }
   document.head.append(script);

If your plugin builds its JavaScript with webpack and uses lazy-loaded chunks, webpack must also be given the nonce so it can add it to the ``<script>`` tags it creates:

.. code-block:: javascript

   if (CFG_GLPI.csp_nonce) {
       __webpack_nonce__ = CFG_GLPI.csp_nonce;
   }

Re-executing scripts
^^^^^^^^^^^^^^^^^^^^

Scripts inserted with ``innerHTML`` are never executed by browsers.
Some code works around this by running their content with ``$.globalEval()``, which no longer work.

Use the ``reExecuteTrustedScript()`` function instead.

.. code-block:: diff

     container.innerHTML = html;
     container.querySelectorAll('script').forEach((script) => {
   -     $.globalEval(script.text);
   +     reExecuteTrustedScript(script);
     });

No inline event handlers
------------------------

Inline event handlers (``onclick="..."``, ``onchange="..."``, ``onsubmit="..."``, ``onmouseover="..."``, ...) are always blocked by the CSP.
There are two ways to replace them.

Attach listeners from a script
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Give the element an identifier (or a ``data-*`` attribute, or a class) and attach the listener from a script carrying the nonce:

.. code-block:: diff

   - <button type="button" onclick="myplugin_doSomething({{ item.getID() }});">
   + <button type="button" id="myplugin_button_{{ rand }}" data-item-id="{{ item.getID() }}">
         {{ __('Do something', 'myplugin') }}
     </button>
   + <script nonce="{{ csp_nonce() }}">
   +     document.getElementById('myplugin_button_{{ rand }}').addEventListener('click', (e) => {
   +         myplugin_doSomething(e.currentTarget.dataset.itemId);
   +     });
   + </script>

When the same behavior is needed on many elements (or on elements loaded through AJAX), a delegated listener, declared once in a JavaScript file of the plugin, is simpler:

.. code-block:: javascript

   // js/myplugin.js, loaded with the `add_javascript` hook
   document.addEventListener('click', (e) => {
       const button = e.target.closest('[data-myplugin-do-something]');
       if (button !== null) {
           myplugin_doSomething(button.dataset.mypluginDoSomething);
       }
   });

.. code-block:: twig

   <button type="button" data-myplugin-do-something="{{ item.getID() }}">
       {{ __('Do something', 'myplugin') }}
   </button>

Passing data from PHP to a script is also easier this way: values put in ``data-*`` attributes only have to be HTML-escaped (which Twig does automatically), while values put in inline JavaScript also have to be JavaScript-escaped.

Use GLPI's ``data-glpi-*`` attributes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

GLPI provides some attributes that cover the most common inline handlers.
Listeners are already registered on the whole document by GLPI, so these attributes also work on elements loaded through AJAX.

``data-glpi-confirm="<message>"``
+++++++++++++++++++++++++++++++++

Asks for a confirmation when the element is clicked.
If the user cancels, the click is cancelled (the form is not submitted, the link is not followed, other click listeners are not called).
The message is plain text, and may contain line breaks.

It replaces ``Html::addConfirmationOnAction()``, ``Html::getConfirmationOnActionScript()`` and the inline ``onclick="return confirm(...)"`` pattern.

.. code-block:: diff

   - <button type="submit" name="purge" onclick="return confirm('{{ __('Confirm the final deletion?')|e('js') }}');">
   + <button type="submit" name="purge" data-glpi-confirm="{{ __('Confirm the final deletion?') }}">
         {{ _x('button', 'Delete permanently') }}
     </button>

.. code-block:: diff

     echo '<button type="submit" name="purge" class="btn btn-danger" '
   -    . Html::addConfirmationOnAction(__('Confirm the final deletion?'))
   +    . 'data-glpi-confirm="' . htmlescape(__('Confirm the final deletion?')) . '"'
        . '>' . _sx('button', 'Delete permanently') . '</button>';

The ``confirm`` option of ``Html::submit()`` and ``Html::getSimpleForm()`` now relies on this attribute, so it can still be used.

``data-glpi-reload-tab="<parameters>"``
+++++++++++++++++++++++++++++++++++++++

Reloads the active tab when the element is clicked, with the given query string parameters (same as calling ``reloadTab("<parameters>")``).

.. code-block:: diff

   - <a href="javascript:reloadTab('start={{ next_start }}');">{{ __('Next') }}</a>
   + <button type="button" class="btn btn-link" data-glpi-reload-tab="start={{ next_start }}">{{ __('Next') }}</button>

``data-glpi-reload-tab-on-change="<parameters>"``
+++++++++++++++++++++++++++++++++++++++++++++++++

Reloads the active tab when the value of the field changes.
The ``%value%`` placeholder is replaced by the new value of the field (URL-encoded); only its first occurrence is replaced.

The attribute can be put on the field itself, or on one of its ancestors (for instance, when the field is generated by a macro that does not allow to add attributes on it).

.. code-block:: diff

   - <select name="filter" onchange="reloadTab('filter=' + this.value);">
   + <select name="filter" data-glpi-reload-tab-on-change="filter=%value%">

``data-glpi-submit-on-change``
++++++++++++++++++++++++++++++

Submits the form of the field when its value changes.
The attribute must be put on the field itself, and has no value.

.. code-block:: diff

   - <select name="glpilist_limit" onchange="submit();">
   + <select name="glpilist_limit" data-glpi-submit-on-change>


``data-glpi-navigate-on-change="<url>"``
++++++++++++++++++++++++++++++++++++++++

Navigates to another page when the value of the field changes.
The ``%value%`` placeholder of the URL is replaced by the new value of the field (URL-encoded).
If the attribute is empty, the value of the field is used as the URL.
Nothing happens if the new value is empty or ``0``.

.. code-block:: diff

   - <select name="item" onchange="window.location.href = '/plugins/myplugin/front/item.form.php?id=' + this.value;">
   + <select name="item" data-glpi-navigate-on-change="/plugins/myplugin/front/item.form.php?id=%value%">

``data-glpi-submit-get-link="<url>"`` and ``data-glpi-submit-get-link-fields="<json>"``
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Submits a ``POST`` form to the given URL when the element is clicked (same as calling ``submitGetLink()``).
The fields of the form are given as a JSON object in the ``data-glpi-submit-get-link-fields`` attribute.
It is what ``Html::getSimpleForm()`` now generates.

.. code-block:: diff

   - <a href="#" onclick="submitGetLink('{{ url|e('js') }}', {{ fields|json_encode }});">
   + <button type="button" class="btn btn-link"
   +         data-glpi-submit-get-link="{{ url }}"
   +         data-glpi-submit-get-link-fields="{{ fields|json_encode }}">
         {{ __('Execute', 'myplugin') }}
   - </a>
   + </button>

It can be combined with ``data-glpi-confirm``.

``data-glpi-check-all="<container id>"``
++++++++++++++++++++++++++++++++++++++++

To be put on a checkbox.
When it is clicked, all the ``.massive_action_checkbox`` checkboxes of the container are checked or unchecked to match it (same as calling ``checkAsCheckboxes()``).
It is what ``Html::getCheckAllAsCheckbox()`` now generates.

.. code-block:: diff

   - <input type="checkbox" onclick="checkAsCheckboxes(this, 'myplugin_list', '.massive_action_checkbox');">
   + <input type="checkbox" data-glpi-check-all="myplugin_list">

``data-glpi-mark-checkboxes="<container id>"`` and ``data-glpi-unmark-checkboxes="<container id>"``
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Checks (or unchecks) all the checkboxes of the container when the element is clicked (same as calling ``markCheckboxes()`` or ``unMarkCheckboxes()``).

.. code-block:: diff

   - <button type="button" onclick="markCheckboxes('myplugin_rights');">{{ __('Check all') }}</button>
   - <button type="button" onclick="unMarkCheckboxes('myplugin_rights');">{{ __('Uncheck all') }}</button>
   + <button type="button" data-glpi-mark-checkboxes="myplugin_rights">{{ __('Check all') }}</button>
   + <button type="button" data-glpi-unmark-checkboxes="myplugin_rights">{{ __('Uncheck all') }}</button>

``data-glpi-readonly-until-focus``
++++++++++++++++++++++++++++++++++

Removes the ``readonly`` attribute of the field when it gets the focus.
This is commonly used to prevent browsers from autofilling password fields.

.. code-block:: diff

   - <input type="password" name="password" readonly onfocus="this.removeAttribute('readonly');">
   + <input type="password" name="password" readonly data-glpi-readonly-until-focus>

Adding attributes to fields generated by GLPI
+++++++++++++++++++++++++++++++++++++++++++++

``Dropdown::showFromArray()`` (and the methods relying on it) and the Twig dropdown macros accept an ``add_data_attributes`` option, that replaces the deprecated ``on_change`` option.
The ``data-`` prefix must not be included in the keys.

.. code-block:: diff

     Dropdown::showFromArray('filter', $values, [
         'value'               => $filter,
   -     'on_change'           => 'reloadTab("filter=" + this.value);',
   +     'add_data_attributes' => ['glpi-reload-tab-on-change' => 'filter=%value%'],
     ]);

.. code-block:: diff

     {{ fields.dropdownYesNo('tree', tree, __('Child entities'), {
   -     on_change: 'reloadTab("tree=" + this.value);',
   +     add_data_attributes: {
   +         'glpi-reload-tab-on-change': 'tree=%value%',
   +     },
     }) }}

No ``javascript:`` URLs
-----------------------

``javascript:`` URLs in ``href`` or ``action`` attributes are blocked by the CSP.
Use a ``<button type="button">`` with a listener or a ``data-glpi-*`` attribute instead.

.. code-block:: diff

   - <a href="javascript:reloadTab('start=0');">{{ __('Start') }}</a>
   + <button type="button" class="btn btn-link" data-glpi-reload-tab="start=0">{{ __('Start') }}</button>

   - <a href="javascript:void(0);" onclick="myplugin_open();">{{ __('Open', 'myplugin') }}</a>
   + <button type="button" class="btn btn-link" id="myplugin_open_{{ rand }}">{{ __('Open', 'myplugin') }}</button>
   + <script nonce="{{ csp_nonce() }}">
   +     document.getElementById('myplugin_open_{{ rand }}').addEventListener('click', () => myplugin_open());
   + </script>

The ``add_link`` parameter of the ``components/tab/addlink_block.html.twig`` template no longer supports ``javascript:`` values: use a real URL, or attach a listener on the button using the ``button_id`` parameter.

Deprecations
------------

The following methods and options generate inline event handlers or ``javascript:`` URLs, and have been deprecated in GLPI 11.0.15 / 12.0.4.

While the CSP is disabled, they keep working and trigger a deprecation notice.
While the CSP is enabled, they are **ignored** (methods return an empty string or display nothing) and a ``E_USER_WARNING`` is triggered each time they are used.
Unlike deprecation notices, these warnings are logged in every environment, including ``production``, so check the GLPI logs for warnings mentioning your plugin.

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Deprecated
     - Replacement
   * - ``Html::addConfirmationOnAction()``
     - ``data-glpi-confirm="<message>"`` attribute.
   * - ``Html::getConfirmationOnActionScript()``
     - ``data-glpi-confirm="<message>"`` attribute.
   * - ``confirmaction`` option of ``Html::submit()``
     - No replacement: the ``confirm`` option still works (it uses ``data-glpi-confirm``), but no additional action can be run on confirmation.
       Attach a ``click`` listener on the button if needed: it is only called if the user confirmed.
   * - ``Html::link()``
     - Write the ``<a>`` element in a Twig template, and use ``data-glpi-confirm`` for the confirmation.
   * - ``Html::printCleanArray()``
     - Symfony's ``dump()`` or ``dd()`` functions.
   * - ``onclick`` key of the ``addbuttons`` option of ``CommonDBTM::showFormButtons()``
     - Attach a listener on the button from a script.
   * - ``onclick`` option of ``Html::getCheckbox()``, ``Html::showCheckbox()``, ``Html::getMassiveActionCheckBox()`` and ``Html::showMassiveActionCheckBox()``
     - Attach a listener on the checkbox from a script (use the ``id`` option to target it).
   * - ``on_change`` option of ``Dropdown::showFromArray()`` and of the methods relying on it
     - ``add_data_attributes`` option with a ``data-glpi-*`` attribute, or a ``change`` listener attached from a script.
   * - ``$onchange`` parameter of ``Dropdown::showListLimit()``
     - New ``$options`` parameter, e.g. ``Dropdown::showListLimit('', true, ['add_data_attributes' => ['glpi-submit-on-change' => '']])``.
   * - ``javascript:`` values of the ``add_link`` parameter of ``components/tab/addlink_block.html.twig``
     - A real URL, or a listener attached on the button.
   * - ``force`` option of ``Glpi\Dashboard\Grid::getCardHtml()``
     - None. It has no effect when the CSP is enabled.
   * - ``cache`` key of dashboard cards definitions
     - None. It has no effect when the CSP is enabled.
   * - ``showHideDiv()`` JavaScript function
     - Bootstrap's `collapse <https://getbootstrap.com/docs/5.3/components/collapse/>`_ component, or a listener toggling the element.
   * - ``toogle()`` JavaScript function
     - A listener updating the field value.

.. note::

   Dashboard cards are no longer cached by the browser when the CSP is enabled, as a cached card would contain an outdated nonce.
   This is why the ``force`` option and the ``cache`` key have no effect anymore.

Checking your plugin
--------------------

To check that your plugin is compatible:

#. Add ``'csp_compliant' => true`` to the ``plugin_version_<plugin>()`` function of your plugin.
#. Make sure only csp compliants plugins are enabled.
#. Browse all the pages of your plugin with the browser developer tools open.
   Each blocked script or handler is reported in the console with a message such as ``Refused to execute inline script because it violates the following Content Security Policy directive``.
#. Check the GLPI logs for warnings about deprecated usages ignored because the CSP is enabled.

Searching your code for the following patterns is a good way to find most of the places to update:

* ``<script`` tags without ``nonce="{{ csp_nonce() }}"``, in Twig templates and in PHP strings;
* ``on[a-z]+=`` attributes (``onclick=``, ``onchange=``, ...);
* ``javascript:`` URLs;
* ``$.globalEval(``;
* ``on_change``, ``onclick``, ``confirmaction``, ``addConfirmationOnAction``, ``getConfirmationOnActionScript`` and ``Html::link``.
