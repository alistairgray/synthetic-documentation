# A relevant heading

When I'm writing an introduction to a tutorial, I always frame it as, _this is something you will learn_. Not as this is how the feature or API works. It's to keep the focus on the reader and what they're trying to achieve, without getting in their way.

## How to do it wrong

Here's an example. Below is an opening paragraph for a tutorial on something called Ready Templates.

> Ready templates are powerful tools that allow you to automate responses when certain conditions are met in your Monitors. They can be thought of as scripts that run in response to specific triggers.
>
> The beauty of Ready Templates lies in their ability to use dynamic variables, which means you can write a single template that adapts to different situations.
>
> Webhooks are a way to send data from one application to another automatically. In the context of Ready Templates, a webhook might be used to notify another system or service when a Monitor is triggered. For instance, you might use a webhook to send a message to Slack, as demonstrated in the example below.

### Why it doesn't work

The above text is purely informational. It explains what the feature is but not what to do with it, or how. This kind of content belongs in a concept or reference page, not in a tutorial.

## How to do it right

In this tutorial, you will learn how to use Ready Templates to automate responses. Firstly, you'll start with simple examples, before advancing towards using dynamic variables, which allow you to reuse the existing templates for multiple scenarios.

### Why it works

This helps set expectations early and saves readers from hitting confusing roadblocks halfway through. I have also noticed that more experienced engineers find this structure easier to navigate, as they tend to skip to the advanced tutorials.

## Prerequisites

Typically in technical documentation, the prerequisites are usually technical based. You may expect to see something like this:

* Java 13
* Maven

However I like to also add knowledge of related services or features.

For example, if service C, requires the use A and B services to function, I list these in the prerequisites section as well. My expanded list is:

* Java 13
* Maven
* Knowledge of Apache Camel
* Knowledge of Service A and Service B

> Crucially, each of these need to have links to the relevant tutorials, either written by me, or by the organization that owns the product or service.

# Create a Ready Template

For this stage of the tutorial, you will need to make a basic example using the template provided in the code block below.

Firstly, define two arguments:

**enable_group** - this determines whether the group should start automatically.

**confirmation_text** - this specifies the text required to confirm a restart.



<Callout icon="❗️" theme="error">
  ## Relevant Warning

  I always ensure that key things to know are given as a callout, either the beginning of the tutorial, or in the most relevant space. They need to be as visible as possible, so that even an engineer diagonally moving through the page will see it.

  This includes things such as destructive or permanent changes that cannot be undone.
</Callout>

<Callout icon="📘" theme="info">
  ## Good things to know

  The above also applies to this section. Ideally the warnings and informational callouts should not go together. This is to help prevent things being missed, but also to not overload the reader.
</Callout>



## Tabled content

I like to include tabled content, such as this list of relevant URLs within the document. I have found that my engineers typically will have some of these pages on tabs, which become resources for them. Having table allows them to shift+click to relevant pages and without getting in their way.

| Endpoint URL                                            | Request Type (Verb | API Docs                                                                            |
| :------------------------------------------------------ | :----------------- | :---------------------------------------------------------------------------------- |
| Related URL goes here eg. /service-name/action-template | The verb used      | Link to the API page. This way they have a source in case they need to troubleshoot |
| /service-name/ready-templates                           | POST               | Relevant link                                                                       |
| /service-name/ready-templates/templateId                | GET                | Relevant link                                                                       |

## Code Examples

I like to give a full, copy-pasteable example first. That way seniors will use this directly, while others can read the breakdown that follows.

```javascript
{
  "name": "ready_template_start_group",
  "nodeId": "c0c94c70-4823-4bc4-bd0d-dd05c1877df2",
  "arguments": [
    {
      "name": "enable_group",
      "identifier": "enable_group",
      "attributes": {
        "type": "BOOLEAN",
        "defaultValue": true,
        "description": "Set to true to automatically start the group when the condition is met."
      }
    },
    {
      "name": "confirmation_text",
      "identifier": "confirmation_text",
      "attributes": {
        "type": "TEXT",
        "defaultValue": "restart",
        "description": "Text used to confirm the restart action."
      }
    }
  ]
}
```

### Broken up code examples

For cases where the code block isn't easily graspable, I break it up into chunks, where I explain each part in greater detail. For senior devs, they tend to skip this part and just utilize the large code block above, while more junior devs, tend to go through the smaller explanations to ensure everything is covered.

#### Step 1 - Define the Template

Every Ready Template begins with a name and a nodeId. These are mandatory fields that you must include in your post

* name helps you identify the purpose of your template.
* nodeId is a unique identifier that links the template to its specific process or node within your system.

```javascript
{
  "name": "ready_template_start_group",
  "nodeId": "c0c94c70-4823-4bc4-bd0d-dd05c1877df2"
}
```

This section tells the system, “I’m creating a template called ready_template_start_group, and it belongs to the node with this unique ID.”

#### Step 2 Add Arguments

Next, define your arguments. These are the variables your template will use when it runs. Arguments make the template flexible and reusable across different scenarios.

```javascript
"arguments": []
```

At this point, you’re just declaring an empty array that will soon contain specific argument objects.

#### Step 3 Add the first argument

The first argument, _enable_group_, is a Boolean value. It determines whether the group should start automatically when a condition is met.

```javascript
{
  "name": "enable_group",
  "identifier": "enable_group",
  "attributes": {
    "type": "BOOLEAN",
    "defaultValue": true,
    "description": "Set to true to automatically start the group when the condition is met."
  }
}
```

#### Quick Summary

* **name / identifier:**  both describe what this variable controls. Keeping them identical simplifies referencing later.
* **type:** tells the system what kind of data to expect (BOOLEAN, TEXT, etc.).
* **defaultValue:** defines the behavior if no other value is provided.
* **description:** a short explanation that improves readability for your teammates or future maintainers.

## End of the tutorial

Here I summarize what the engineers have completed, along with next steps. Something like this:

**By the end, you can:**

* Create a Ready Template that triggers on a monitor event.
* Reuse the same template across scenarios using dynamic variables.
* Integrate a webhook (e.g., Slack) to notify downstream systems.

## Troubleshooting

For troubleshooting, I have had several options to list here.

The main source of troubleshooting is gathering information from the internal developers and technical solutions folks who work directly with customers.

There have been times where that's not been possible, for example if there is a new service or product. For those situations, the initial sources are myself, from experimenting with the service or product or the developers themselves for insights.

| Symptom                                                 | Possible Cause                                                            | Solution                                                                                  |
| :------------------------------------------------------ | :------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------- |
| Template fails to trigger                               | The condition in your Monitor isn’t met, or enable_group is set to false. | Confirm that the Monitor criteria are valid and the Boolean argument is true.             |
| Template executes, but no external notification is sent | Webhook endpoint not configured or unreachable.                           | Check the webhook URL, credentials, and that your service accepts incoming POST requests. |

I usually close the table with a short checklist of general debugging strategies. This helps readers who don’t see their exact issue listed.

### General checks

* Validate your JSON syntax using a formatter or linter before uploading.
* Recheck your node or monitor IDs; a mismatch can silently break triggers.
* If using a webhook, confirm the receiving service returns a 200 OK response.
* Use test data to isolate the template’s behavior before connecting it to live systems.
* When in doubt, enable verbose logging to capture execution traces for deeper analysis.

### Still not working?

_If you're still encountering issues, reach out to us, via the **chatbot**, or via this messaging service **here**. We'll help you solve it!_

This section is absolutely critical to have, regardless of if the solution is just a syntax correction or something more. It's critical because your engineers, your customers will need a way to resolve the issue via technical support, and it should be listed here in the right way.