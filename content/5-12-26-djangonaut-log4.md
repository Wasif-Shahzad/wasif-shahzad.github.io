Title: Djangonaut Space Log 4: Getting my PR merged!
Date: 2026-12-05 09:50
Category: Open-Source Software, Django, Django Debug Toolbar, Djangonaut Space, Javascript, Backend, Python
Tags: Django, Djangonaut-Space
Summary: I finally got my PR merged!
Featured: True

> If you are new around here, I highly suggest reading [Part 1]({filename}21-10-26-djangonaut-space.md), [Part 2]({filename}28-10-26-djangonaut-log2.md) and [Part 3]({filename}13-11-26-djangonaut-log3.md) of this series.

> The changes after this were mostly about refactoring the code around the backend changes and that how it could be optimized but that part is not done yet so I will discuss that in the next blog which will be probably also say that **I have my PR merged, finally :sob:**.

**Yes, It did get merged!!!**

---

Last time around, I had the refactoring of the backend code and tests left to be written. If you have read Part 3 then you might be familiar with this piece of code.

```py
    def _get_history_rerender_context(self):
        # Always rerender the button.
        context = {"button": render_to_string(
            "debug_toolbar/includes/panel_button.html", {"panel": self}
        )}
        if self.is_historical:
            context["content"] = render_to_string(
                "debug_toolbar/includes/panel_content.html", {"panel": self}
            )
        return context
```

After adding this, the context had all the panels as the keys of a dictionary. There were these 2 tests that are making assertions about what is returned in the context.

```py
    def test_history_sidebar(self):
        """Validate the history sidebar view."""
        self.client.get("/json_view/")
        request_id = next(iter(get_store().request_ids()))
        data = {"request_id": request_id, "exclude_history": True}
        response = self.client.get(reverse("djdt:history_sidebar"), data=data)
        self.assertEqual(response.status_code, 200)
        self.assertEqual(
            set(response.json()),
            self.PANEL_KEYS,
        )

    def test_history_sidebar_includes_history(self):
        """Validate the history sidebar view."""
        self.client.get("/json_view/")
        panel_keys = copy.copy(self.PANEL_KEYS)
        panel_keys.add(HistoryPanel.panel_id)
        panel_keys.add(RedirectsPanel.panel_id)
        request_id = next(iter(get_store().request_ids()))
        data = {"request_id": request_id}
        response = self.client.get(reverse("djdt:history_sidebar"), data=data)
        self.assertEqual(response.status_code, 200)
        self.assertEqual(
            set(response.json()),
            panel_keys,
        )
```

And previously, because HistoryPanel and RedirectsPanel were not the part of the context, they were missing from the panel_keys. Moreover, there was also the need of an assertion on the HistoricalPanels (basically Panels that are not HistoryPanel or RedirectsPanel) having the panel_content. Both of them were pretty straight forward. You can see the updated tests in this [commit](https://github.com/django-commons/django-debug-toolbar/pull/2517/changes/83ee27d29e17a675678a2047511179e3333b3351).

With the changes that were made, the backend tests only needed this small change. But the frontend tests needed a lot more. `history.js` previously did not have a file for its tests so it was my job to create that. And I am very bad at async things. Even though I have previous experience of working with vitest at my internship, I still do not feel comfortable with it.

I read `utils.test.js` and tried understandings how tests were written there. Then I went to vitest docs, tried to understand the mocking. But still, I was not sure about how things will be done. So I went to the big big chatbot ChatGPT :P. I understood how it wrote the test, and then wrote it out by my hand once I was sure that its correct. There were some concerns by Tim over how the DOM was implemented but, right now, all of the tests are written that way. Changing everything was beyond the scope of this PR as said by CodingJoe so we left those changes for future. You can read the final `history.test.js` file [here](https://github.com/django-commons/django-debug-toolbar/blob/main/tests/js/history.test.js).

There was also the refactoring of the code in `history_sidebar` view. There were a lot of commit-review rounds with Tim. At the end, we completely removed the method that was added to the Panel class last time. And, changed `history_sidebar` to this:

```py
for panel in toolbar.panels:
    panel_context = {"panel": panel}
    context[panel.panel_id] = {}

    context[panel.panel_id]["button"] = render_to_string(
        "debug_toolbar/includes/panel_button.html", panel_context
    )
    if not exclude_history or panel.is_historical:
        context[panel.panel_id]["content"] = render_to_string(
            "debug_toolbar/includes/panel_content.html", panel_context
        )
```

After all of these changes were made and CodingJoe gave his thoughts on the DOM concern in the JS tests, Tim made a few small changes and my PR was **finally merged**. 

It took me 6 weeks to get there but it was worth it! From struggling to even find what the issue is to a merged Pull Request was an amazing journey. I learned a lot of things, wrote these blogs. Had amazing mentors. I just can't express how happy I was after seeing it get merged.
