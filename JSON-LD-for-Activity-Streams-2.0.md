Below you can find the JSON-LD Activity Streams 2.0 standard for the application.

```
{
                            "@context": "https://www.w3.org/ns/activitystreams",
                            "summary": "{} spelled {} to {}".format(actor_fullname, orig_text, spelled_text),
                            "type": "Create",
                            "published": published_date,
                            "actor": {
                                "type": "Person",
                                "id": actor_profile_url,
                                "name": actor_fullname,
                                "url": actor_profile_url
                            },
                            "object": {
                                "id": target_spell_url,
                                "type": "Note",
                                "url": target_spell_url,
                                "name": orig_text,
                            },
                            "target": {
                                "id": object_spell_url,
                                "type": "Note",
                                "url": object_spell_url,
                                "name": spelled_text,
                            }
                        }
```