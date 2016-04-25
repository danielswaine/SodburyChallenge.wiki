# Current (Open) Issues

## X7 Clipper Pattern [feature]

Not for initial release.

Create SVG files to represent all the different clipper patterns available and
display next to the route's checkpoints.

Patterns would change every year.


## X18 Database authorisation [enhancement]

Postgres currently trusts all local connections to the database since I can't
get Unicorn to supply a password at runtime. This is fine while there is only
one app running on the server but it is probably good practice to tighten the
permissions when possible.

Possible approaches:
- Create a separate db role in Capistrano whose system username matches its
  Postgres role name (that way we can use peer/ident authentication); or
- Do away with Unicorn and install Phusion Passenger instead.

Both of these options seem a little more trouble than they're worth at present,
but its an enhancement for the future.


## X59 Add AJAX functionality [enhancement]

> - Periodically update the clock with server time on all pages.
> - Update finish times on public home page.
> - Update all times on private home page.

Having a quick google, there's a gem called Best in Place, could this be used
to update the required times?

Not the end of the world for this one by first release. Scoring is more
important don't you think? :stuck_out_tongue:

> Yes that would be great! Having a separate form for them was going to be a
> bit cumbersome. Do you fancy giving it a go?

I'll give it a go :) it looks reasonably simple, hope I haven't spoken too
soon!

Although looks like you've already started!

> All I've done is install it haha, I'll leave it and work on the scoring
> instead. I think you'll need to replace the if statements cause they only
> update on refresh.
>
> ---
>
> Could you add it to the challenge date and time allowed fields on the
> challenges page as well? That way we can dispense with the edit button and
> replace it with a manage route button.

Okay I'll have a go at it. How's the scoring going?

I'll see what I can do...

> AJAX instead of `<meta>` refreshing will let us use turbolinks again.


## X60 Add thorough unit tests [feature]

This is quite important now that we're planning on adding new features.


# 61 Deal with challenges from more than one year [bug]


## X87 Cannot score teams that visited no checkpoints e.g. due to dropping out [bug]

A team drops out before starting so therefore there wil be no times associated
with that team and also no checkpoints. If you try to publish without anything
written in the visited checkpoints, you cannot publish results...

> I think we should update the whole time logging form to make it more obvious
> what the fields do:
>
> - Start time field with a 'dropped out' checkbox next to it. When checkbox is
>   selected the time field should be disabled and `actual_start_time` should
>   be set to nil upon commit. The checkboxes on the subsequent time fields
>   should also become automatically selected.
> - Phone in time field with `forgot` checkbox next to it. Selecting checkbox
>   disables field, sets `phone_in_time` to nil on commit, but doesn't affect
>   the other time fields.
> - Finish time field with 'didn't finish' checkbox next to it which disables
>   finish time field and sets `finish_time` to nil on commit.
>
> We could improve the status page by replacing predicted time with `N/A` for
> times that have been force set to nil because of drop outs etc. 
>
> ---
>
> I'll make a separate issue for that.


## X88 Data Logging [enhancement]

Perhaps record who enters what data...


## X89 More user control [enhancement]

For example, only admins can enter scores/challenges/teams and non-admins only
can log correct times? Something along those lines...

> This should be fairly straightforward to implement :)


## X90 Improve time logging UI [enhancement]

> I think we should update the whole time logging form to make it more obvious
> what the fields do:
>
> - Start time field with a 'dropped out' checkbox next to it. When checkbox is
>   selected the time field should be disabled and `actual_start_time` should
>   be set to nil upon commit. The checkboxes on the subsequent time fields
>   should also become automatically selected.
> - Phone in time field with `forgot` checkbox next to it. Selecting checkbox
>   disables field, sets `phone_in_time` to nil on commit, but doesn't affect
>   the other time fields.
> - Finish time field with 'didn't finish' checkbox next to it which disables
>   finish time field and sets `finish_time` to nil on commit.
>
> We could improve the status page by replacing predicted time with `N/A` for
> times that have been force set to nil because of drop outs etc.

Could improve other UIs:
- Have all the team's scoring information on one screen, so this would include
  times, visited checkpoints etc. 
- Also for the team page, possibility of seeing which bonuses they got rather
  than just leaving it in the background.


## X92 Remove dependence on `root_url` [bug]

> \#91 changes the target of `root_path` and `root_url`. We need make a new
> named route for the start times/status page and go through the controllers
> replacing `root_path`/`root_url` with it so that actions still work as
> expected.


## X93 Team Updates [feature]

The event control room monitor all teams and as location updates are sent in
(via phone/radio/text), these updates are written down on paper. Possibility of
adding this to the app.

Thinking about it, might be easier just to continue this on paper.


## X94 Plot Checkpoints to a Map [feature]


## X95 Team Member Info [feature]

Be able to enter team members' info for a few different uses:
- Auto generate a named certificate for each person
- Have the required contact details for parents of each member on record
- It could also be used for signing in and out

> Certificates and details will be fairly straightforward. You’ll just need a
> new `members` table where
> ```ruby
> class Member < ActiveRecord::Base
>   belongs_to: :team, inverse_of: :members
> end
> ```
> and `Team` will need to `has_many: :members, inverse_of: :team, dependent:
> :destroy`.
>
> Using details as sign in credentials might be a bit more tricky...

I thought it would be straightforward.

Sorry when I say signing in/out, that is of the event not the app. So when a
team member arrives they are signed in and when they're finished, they sign
out. Basically so we know who we have under our radar if that makes sense.

> Ah I get it now :stuck_out_tongue: Yeah that would be cool.


## X96 Leaders Category [enhancement]

There was talk of a section for Leaders.


## X97 Statistics [feature]

- Record how many times a checkpoint was visited on a yearly basis and view on
  a bar chart perhaps.

Plus others as I think of them.

> Checkpoint visited information is already stored, so we just need a
> Checkpoint helper that exposes it to the relevant view.


## X98 Need to update Wiki [enhancement]

Added start_point column to goals. This is used in the Goal Checkpoint PDF.
Added members table


## X99 Goal Checkpoints [bug]

You can add the same checkpoint twice on one challenge.


## X101 Start Point [bug]

You can add two start points when setting a route.


## X103 Master List of checkpoints for the year [enhancement]

We usually have a list that contains all the checkpoints used in that
particular year that shows: checkpoint number, grid ref, description, score and
which section(s) it's used.

Need a method of doing this.
