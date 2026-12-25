# Tool interface principles

These principles specialize the [general principles](general-principles.md) for the interfaces of commands, scripts, and tools that agents can call. Apply them in proportion to the interaction, even for a small utility.

## 1. Establish who calls the tool and who consumes the result.

Distinguish a person scanning output, an agent interpreting it, and a program parsing it. The caller and consumer may differ. Use the request, existing contracts, and actual usage to identify them. If it remains unclear who will invoke the tool or consume its results, discuss that with me before making choices that depend on it.

Where consumers share needs, prefer a common interface. Give programs a dependable contract for the data and outcomes they use. An agent reading a result may need no separate format.

## 2. Make the intended operation easy to discover and invoke.

Use consistent terms and predictable inputs. Make defaults, effective scope, and consequential effects clear before invocation. Let callers use the information they already have, select what they need, and pass results directly to related operations.

Prefer non-interactive use for agents, automation, and shared interfaces. Reserve interaction for cases where it helps the intended user.

## 3. Favor brief defaults and disclose detail progressively.

Return what the consumer needs to interpret the result and act on it. Prefer a shorter default even when investigation takes another call. Make further detail discoverable and let callers request it directly when they know they need it.

Keep presentation compact and clear without styling. Reserve richer presentation for explicitly human-facing tools where the user or project calls for it. Never let brevity hide a limitation that changes the meaning of the result.

## 4. Organize information around its use.

Choose what to include, how to group it, and what comes first according to the consumer's task. Preserve meaningful relationships such as input correspondence, chronology, and hierarchy. Keep equivalent results predictably ordered where callers compare or revisit them.

## 5. Make outcomes and effects unambiguous.

Distinguish an empty result, a completed check with findings, incomplete work, and failure. Make clear what the tool examined or changed and what the consumer can see. A partial view of a complete result and a partial execution call for different next steps.

When something goes wrong, identify the affected subjects and the cause when known. Give callers enough information to recover without repeating successful work.

## 6. Verify the interaction as delivered.

Check whether the intended caller can discover the operation, invoke it, understand the outcome, and take the next step from what actually reaches them. Account for the terminal, pipeline, or agent environment in which the result is consumed.
