## Standing acceptance criteria

Reusable checklists, one block per kind of surface the product has. A ticket that builds a surface **walks that surface's block** to spot risks: an item that applies to the ticket and would catch a mistake a builder could plausibly make becomes a criterion, written with the ticket's real nouns (the record, the role, the screen, the command). A block is never copied whole into a ticket, and no criterion carries a tag.

**Write it out, never reference.** "Usual list behaviour applies" or "see the form block" is how a screen ships without the affordance everyone assumed it had. The builder and the verifier see the ticket's criteria and nothing else: a criterion that is not written is a behaviour that is not built.

**A standing item never adds a control or a surface.** Write one only for what the ticket already has: a block's sorting, filter, search, paging, export or navigation item becomes a criterion only when the requirements or the ask name that control, and otherwise is left out (under `## Out of scope`, "No sorting: not asked", when a reader might expect it). Code refuses a `list` criterion on sorting, filters or paging the ticket's ask does not name.

**An item that does not apply, or would pass anyway, is left out.** Most items of a block are left out of most tickets; that is the point of a checklist.

A ticket that builds several surfaces walks several blocks. An item two blocks share is written once. A GUI ticket walks `ui` and the block of its surface's targets (`ui-web`, `ui-mobile`, `ui-desktop`); a CLI, API or library ticket walks its kind's block. Only the blocks of this product's surfaces are listed below.

**A criterion that crosses surfaces is written where both exist.** "Opening a row lands on that record" needs the record's screen; "a record created in the form appears in the list" needs the form and the list. Write such a criterion only into the ticket that builds the later of the two; on the earlier ticket, name that ticket under `## Out of scope` instead.
