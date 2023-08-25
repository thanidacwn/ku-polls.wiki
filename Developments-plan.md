The application will be implemented in 3 iterations. Each iteration has a duration of 1 week.

## Timeline
<!DOCTYPE html>

Iteration | Features
-- | --
1 | Display a list of poll questions
  | Visitor can select a poll and submit vote for a choice. His vote is added to the total.
  | Visitor can see total votes for each choice in a poll
  | A Poll has a start date & is visible only on and after this date
  | Administrator can add or modify poll questions and choices
2 | A Poll has an end date. No voting allowed after the end date.
  | Question has methods for is_published and can_votewith unit tests.
  | Navigation: user can return to polls list screen from any page or view results w/o voting.
  | Navigation: user can go directly to poll results page from the polls index.
  | If user enters URL of a poll not yet published then redirect him to polls list page.
  | Separate sensitive configuration data from code.
  | Automate running of unit tests.
  | Add code coverage to measure how well unit tests cover our code.
  | Improve formatting of poll detail and poll results page. Layout things in columns.
3 | User must authenticate (login) in order to vote.
  | Unauthenticated users cannot vote, and poll detail page has a link to login page.
  | Each user has only one vote per poll question.
  | A user can change his previous vote while a poll is open.
  | Provide instructions for installing and running application.
  | Provide sample data for polls, and instructions how to import it.



## Milestones
<!DOCTYPE html>

Iteration | Milestone
-- | --
1 | Application displays a list of active polls and allows voting on each poll.
  | Application shows total "votes" for each choice in a poll. Results are persistent across restart.
2 | Ending date of a poll is enforced.
  | User can easily return to polls list from any page. Does not need to use browser "Back" button.
  | If a URL of unpublished poll is entered, user is redirected to polls list page.
3 | Users can login and logout.
  | Logged-in users can vote, but allowed only 1 vote per poll. User can change his/her vote on a poll.

<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); caret-color: rgb(173, 186, 199); color: rgb(173, 186, 199); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><a id="user-content-software-process" class="anchor" href="#software-process" aria-hidden="true" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a></h2><br class="Apple-interchange-newline">

## Software Process
* Iterative and Incremental Development with 1 week iterations
* `Iteration plan` with goal, milestones, and tasks updated before start of each iteration
* Project board and Issue Tracker are kept up-to-date and show actual status
* Github Flow to manage development using branches
* `Unit testing` and code review of all code
* Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.

## Technology and Tools
* `Python` - programming language for server-side web application.
* `Django` web framework used for the application.
* `Python extensions` as needed, such as `python-decouple` to externalize configuration.
* `Github` as source code repository, issue tracking, and automatic testing.
* `Github Wiki` for project documents.
* `Github Project` for backlog, tasks, and work management.
* `VSCode` (Eclipse) for coding.

## Open Issues
* How to respond to Pull Requests on an individual project?
* Do we have time to add deployment to a cloud service?