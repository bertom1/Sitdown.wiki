Interactive Lucid Chart Link [Here](https://lucid.app/lucidchart/77bf8000-6e25-4005-9a01-c66f300e0177/edit?invitationId=inv_d029a1e3-4b04-4a01-ac7b-f13513719abe#)  
## Schema breakdown  
#### Tables
Events table: stores all existing events and their details. The Event_Date field can be used for filtering events that have already passed.  
User table: stores all existing users and information.  
Invite table: store all event invites sent between users. The invite_status field can be used to distinguish between accepted or declined invites. It can also be used to track the guestlist for each event (this can also be separated into its own table). **Idea**: use a discriminator to distinguish if a guest has edit privileges for the event.
Message Table: store messages sent between users. Needs discriminator for identifying if the message was sent in a group chat or between individual users. Needs relationship defined.
Item table: store items that are listed to be brought to events. Needs relationship defined.
Possibly need a group chat table to be used for storing group chats and their participants. May also be required for message discriminator.
#### Relations
Event <-> User: Many to Many, Invite table is used as a junction table for mapping each user to their events.
