# Session Prompts

All user prompts from this session, in chronological order:

## 1. Initial Build Prompt
> This project contains design artifacts exported from Stitch in the 'design/' directory. Build a complete, working web application that faithfully reproduces these designs.

*(Design artifact prompt in `design/prompt.txt`:)*
> Build me an app with screens that look like this. You can hotlink images from the html

## 2. Disqus Discussion Forum Integration
> Install disqus-react and embed a discussion forum at the bottom of the main page using the following code. Do not wrap anything in CSS:
>
> ```jsx
> import { DiscussionEmbed } from 'disqus-react';
>
> <DiscussionEmbed
>     shortname='trading-view'
>     config={
>         {
>             url: this.props.article.url,
>             identifier: this.props.article.id,
>             title: this.props.article.title,
>             language: 'en' 
>         }
>     }
> />
> ```

## 3. Error Fix Request
> Fix the errors in the app
> *(Reported error: `Script error.`)*

## 4. Collate Prompts
> collate all prompts and save into PROMPTS.md file
