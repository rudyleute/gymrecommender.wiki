
# Software engineering, 2024/2025 academic year
### University of Zagreb
### Faculty of Electrical Engineering and Computing
## Gym Finder
**Team: <TGSE.2>**
**Mentor: Vlado Sruk**

Welcome to the Gym Finder wiki!

### Power Point presentation - link
https://ferhr-my.sharepoint.com/:p:/g/personal/ms54783_fer_hr/EfjmOnGp0qJJlAN6r_UCAKcBxo_lUmZwACpw4G92dNoDUA?e=ygN56I

### Current version of app: info

## Authentication  
Logging in, signing up and logging out functionality is implemented with the help of the Firebase
Each account type has its own designated page for logging in and signing up. They can be accessed by directly typing the URL of the respective pages in the address bar or navigating there by clicking on the respective icons on any of the available login pages.  
/login  
/login/gym  
/login/admin  
/signup   

Clicking on the rightmost button in the header (if the user is not authenticated) will redirect the user to the default login page. As the majority of the users will be regular users, the default login page is the login page for the accounts of the type "user"

![image](https://github.com/user-attachments/assets/ea45e59b-ab87-4f46-93b7-1225c1527e85)

From that page, it is possible to navigate to the login page of all the other account types or the signing-up page for accounts of the type "user".

![image](https://github.com/user-attachments/assets/179820ae-edcc-4d9a-99c7-a0b906036d26)


For security reasons, it is not possible to create an account of type 'admin' or 'gym' via a regular sign-up. Only admin accounts can create accounts of type 'gym' and 'admin'. Those accounts still require interaction with a confirmation email in the same way as it happens for user accounts upon signing up

Each sign-up and log-in form has a validation of the fields implemented, denoting the required fields and showing the corresponding errors (if any) above the respective fields or in the toaster.

Initially, there are no dummy accounts of the type user in the system, which means that it is necessary to sign up in order to get access to the account functionalities of the respective account types. It is important to sign up with an email that you currently have access to as an email verification message is sent to that email, and logging in with the newly created account of any type is not possible without successfully verifying the email

![image](https://github.com/user-attachments/assets/8f178214-5a26-4b60-bc6b-4eb92043f263)


After successful submission of the sign-up form, each user is redirected to the login page for the accounts of type "user". For other account types, as they can be created only by the accounts of type "admin" no redirection or logging out from the admin account-creator is happening

After the user is successfully logged in, he/she gets access to the pages and functionalities specific to this type of account. All those pages are implemented and can be navigated to by clicking on the respective icons in the header or designated buttons on the pages. 
If the non-authenticated user tries to access the pages that are account-specific, this user is redirected to the default login page

While the user is logged in, regardless of the account type, all the log-in and sign-up pages are not available - when trying to type the respective URLs in the address bar of the browser, the user will be redirected to the home page of the application

In order to log out (only for authenticated users) it is necessary to press the rightmost button in the header

## Account management

Each account has a designated page for the management of the account. Navigating to the page is possible via typing the corresponding URL directly in the search bar or via pressing the account button in the menu

![image](https://github.com/user-attachments/assets/7dcdf7eb-2367-40e3-983c-a0fb7eeb0e12)

### Editing information

On the account management page, it is possible to view information about the current account and request changing fields "First Name" and "Last Name". It is not possible to change the user's username or user's email address despite the fact that both of the fields are present in the form - the inputs are disabled and upon form submission, these input fields are ignored

After the user of the account is done with changes, the "Save" button must be pressed in order to save the new information to the database. The result of the operation (either a success or an error message) will be shown to the user via a toaster

![image](https://github.com/user-attachments/assets/47fb42a1-b870-4e63-b3f6-4910e0cc78f7)

### Changing password
Each user of each account can change his/her password upon request. To do so, the "Change password" should be pressed which will trigger a modal window appearing

![image](https://github.com/user-attachments/assets/4ecac5d1-351c-4b86-9592-33f3db6be61c)

In the modal window, the user of the account has to type in the current password in the topmost field for security reasons and type in the new password twice. The new password in both fields must match in order for the form to be successfully submitted.

![image](https://github.com/user-attachments/assets/9f21dce4-9a04-4ec6-9d65-093523aa0ae4)

Upon successful submission of the form, both passwords are sent to the backend where additional checks are performed. If the provided current password is not correct or the new password matches the current one, a corresponding error will be shown to the user via toaster

![image](https://github.com/user-attachments/assets/b9816578-2cb3-44a6-ba82-4015e32d6441)
![image](https://github.com/user-attachments/assets/e7740359-7474-4af0-8a99-b38f58f9c575)

If all the checks are successfully passed, the password is changed both in the Firebase and in the local database and the user of the account is logged out and has to log in using the new password

### Deletion of the account
Each account's user can request the deletion of the account. The corresponding button "Delete account" should be pressed, which will result in the confirmation window appearing. In order to proceed, it is necessary to enter the current password correctly

![image](https://github.com/user-attachments/assets/1248ce8d-b066-48e1-a95a-bcb52afaa528)

If the provided password is not correct, the deletion procedure will be aborted and the user will be notified via toaster

![image](https://github.com/user-attachments/assets/5b114a16-7f72-41b8-9de8-baab516c49ab)

If the provided password was the correct one, the account is deleted both from Firebase and the local database without an opportunity to revert this action and restore the account. After the deletion is successfully completed, the email of the deleted account can be used again to get registered in the system to create an account of any type available

## Recommendations

The main page of the application is devoted to the formation of gym recommendations and is available for both authenticated and non-authenticated users

![image](https://github.com/user-attachments/assets/76a682dd-4701-4619-bdcc-fa1c71529726)

The first required step is selecting the location for which the gym recommendations should be formed. There are two ways to do so
* pressing the "Get your current location" button that will automatically retrieve the current location of the user and mark it on the mark
* directly clicking at the desired location on the map

![image](https://github.com/user-attachments/assets/c40a2cd7-6e4b-4d60-9284-3072e59c9b60)

Selecting the location will enable interaction with the preferences of the request. Each user can customise the following parameters
* **Price/time ratio**  
During the calculation of the recommendations, this ratio will be used in order to adjust the weights and favour the gyms with the lower cost or the lower travelling time depending on the value of the parameter
* **Membership length**  
The selected membership length will be the main contributor to the price calculations. The possible values are "1 month", "6 months" and a "Year". If the "1-month" option is chosen, the recommendations are based on the monthly membership prices only and half-a-year and a-year membership prices are not taken into consideration at all
* **Preferred departure time**  
Each user can set the preferred departure time for which the travelling time will be calculated. It will allow the calculated travelling time to take into account the predicted traffic jams for the selected time.  
If the time of the request is after the set departure time, the departure time is analyzed for the following day. If the departure time is after the request's time, the calculation is done for the day of the request.  
By default, the preferred departure time is set to 17:00  
* **Max membership price**
The maximum membership price that the user is willing to consider. By default, the value is set to 1000. If not changed, the membership price does not have any limitations. Any other chosen value would mean that the gym with the price of the membership of the selected length (membership length preference) that exceeds the set maximum membership price will not be selected  
* **Min overall rating**  
Each user has the ability to take into consideration only gyms that have a certain minimal overall rating. By default, the value is 1, which means that all the available gyms are retrieved. If the value of this parameter is set to any other value, only the gyms that have an overall rating of more or equal to that value will be selected  
* **Min congestion rating**  
Analogously for the congestion rating of each gym  

![image](https://github.com/user-attachments/assets/4349fe6e-7a5f-4d7d-96e2-5b0ebade0514)

In order to calculate the recommendations for the selected location based on the selected preferences, the user must press the "Apply" button.

When the request for the recommendations is submitted, the app will retrieve the city and the country for the selected location and check in the local database whether there are gyms stored for that city and country. If not, they are automatically retrieved from the Google API for the selected city and stored in the database, after which the app proceeds to the calculation of the recommendations  
The app assumes that the user uses public transport in order to get to the gym and there is no way to change this

Two recommendation ratings will be provided to the user if possible - main and secondary.  
The main recommendation rating will consist of the top 5 gyms that have values for all criteria set. The criteria are  
* membership price  
* travelling time  
* overall rating  
* congestion rating  

If at least one of the aforementioned criteria is not set (there is no membership price set, for example), the gym is automatically excluded from the main rating and is considered for making the secondary one (top 3 gyms)

It is important to notice that Google API does not provide any information regarding membership prices, which means that in case of not having any gyms stored in the database and if gym accounts have not set the prices for the gyms stored in the database, the main rating may not have any gyms in it.  
The secondary rating is always available  

After the recommendation rating is calculated, the result is shown to the user

![image](https://github.com/user-attachments/assets/c3329fc5-7bde-4e27-af66-39b1c2205b62)

The start location is shown as a marker of a blue colour. The main recommendations are shown in orange and the secondary recommendations are shown in blue. Clicking on each card on the left will highlight the corresponding marker on the map and vice versa. When clicking on the marker, the list of cards is scrolled to the one associated with this marker

![image](https://github.com/user-attachments/assets/8c69d3c2-7102-47e4-877b-7bf82a2e23fa)

The cards of the gyms to the left contain the calculated ratings for each of the gyms, total price (membership + travelling price), travelling time, and the address of the gym. All of the ratings are calculated based on the selected preferences of the request

![image](https://github.com/user-attachments/assets/c279f716-29e3-4087-b9a1-9bf11d18611a)

It is also important to notice that there may be no recommendations to show for some parameters of the requests. For example, if there are no gyms that have congestion ratings set in the city of the selected location and the user chose any value other than 1 in the preferences for the congestion rating, no gyms in both main and secondary ratings will match the criteria of the request

![image](https://github.com/user-attachments/assets/c8963ee2-6e9a-4c64-ac16-b7127f49eea2)

After each successful request submission, each user is prohibited from making recommendation requests for two minutes regardless of the authentication status, and the corresponding countdown is shown at the place of the "Apply" button.

![image](https://github.com/user-attachments/assets/c69fa686-acf8-402f-adff-8c23d4ad9328)

### Non-authorized users and authorized users of the 'gym' and 'admin' account types

The results of the request are shown on the main page. Upon reloading the page, the standard main page is shown and it is no longer possible to access the calculated recommendations

### Authorized users of the "user" account type

The request with all the preferences is stored in the database alongside the recommendations and it is possible to review these requests and recommendations later on the history page

## User accounts

The basic account type. Account-specific functionalities rating gyms, browsing through the history of recommendations, bookmarking gyms and notifications


### Rating gyms
![image](https://github.com/user-attachments/assets/20b31c45-53f0-4a72-9b56-00c039fa69a5)
![image](https://github.com/user-attachments/assets/07c14f08-e5b4-4a55-a942-4510856f6beb)

In order to rate the gyms it is necessary to select the location on the map by clicking on the respective place on the map or by clicking on the "Get your current location" button. This will trigger the retrieval of all the gyms in the city the selected location is placed in

![image](https://github.com/user-attachments/assets/d56eec30-d389-4dbf-8eeb-71254d3fc48a)

After that, the user should choose the respective gym on the map and click on the marker

![image](https://github.com/user-attachments/assets/3a8badf2-4304-4d2c-8950-73e725a597cf)

In the top part of the corresponding pop-up, the user should press the star sign which will trigger the modal window with the form for leaving the rating to appear

![image](https://github.com/user-attachments/assets/7896efe7-9c77-400e-88c0-c61ef8ff9f22)
![image](https://github.com/user-attachments/assets/55c74e7a-ef31-4dc0-acf2-63d1fc6f3cf7)

The user will be able to leave both the congestion and regular rating in the same place by providing the integer rating (a number from 1 to 5) as a regular rating for the gym and selecting two options for the crowdedness and average waiting time at the gym that is the most aligned with the actual experience of the user. It is mandatory for the user to also specify the time of the visit

![image](https://github.com/user-attachments/assets/ef05364c-ea8d-4c78-bd83-4d0b256a82a2)
![image](https://github.com/user-attachments/assets/37f9ae60-02fd-45cd-ae4a-707ca8abbd8e)

After the user is done rating the gym, an Apply button must be pressed in order for the rating to be submitted. The success or failure of the submission will be marked via a respective message in the toaster

![image](https://github.com/user-attachments/assets/51a71684-d58f-48b9-bb5a-ad491f6445ea)

For the gyms that has already been rated by the user, a corresponding rating will be shown instead of the empty star and the user will not be able to rate the gym one more time or to edit the already submitted rating

![image](https://github.com/user-attachments/assets/61ea5f9e-6ee3-42e1-8b63-2c0c27e8b009)

Both external (retrieved from Google API) and internal ratings are equally important and are taken into consideration when calculating recommendations. Congestion ratings exist only within our app and they are one of the criteria for calculating the recommendations as well

## Bookmarks

In order to bookmark the gym the user should go to the same page as for rating the gyms and perform all the same actions up until the moment when the marker is clicked on.  
Next to the star icon that has already been mentioned, a bookmark icon is located. It is enough to press this icon in order to bookmark the gym

![image](https://github.com/user-attachments/assets/dc302008-ddc1-4604-b22d-f61ac698b103)

The success status of the bookmarking request will be shown to the user via a toaster message, and the gym will be shown as bookmarked

![image](https://github.com/user-attachments/assets/91aaa321-d3dc-4df3-a4be-bc11cf3d08bf)

In order to remove gyms from the bookmarked it is enough to press the corresponding icon

![image](https://github.com/user-attachments/assets/95f69040-431c-4292-acd7-8b1ab694c0f3)

The success status of removing the gym from bookmarked will be shown to the user via a toaster message, and the gym will be shown as not bookmarked

![image](https://github.com/user-attachments/assets/cba16ff3-289b-4607-a0b6-853eb0fbb5bf)

### List of bookmarks
It is possible to see the list of all bookmarked gyms for the account. To do so the user should navigate to the history page and scroll down to the bottom section

![image](https://github.com/user-attachments/assets/bbe5dd49-0c84-4b89-9740-dd132aa59c6b)
![image](https://github.com/user-attachments/assets/818d666e-6c69-4ef2-a70a-cbab23208f5f)

Basic information about each of the bookmarked gyms is present on each card. If not all bookmarked gyms are visible, the user has an opportunity to scroll to the left or to the right by pressing a respective arrow icon.

![image](https://github.com/user-attachments/assets/3a340d4e-ae1a-4be6-b0da-ad5d8d6f6c7d)

Each gym can be removed from the bookmarked by clicking on the "Remove bookmark" of the corresponding gym. The corresponding success status message will be shown via the toaster and upon success the gym will be removed from the carousel

!![image](https://github.com/user-attachments/assets/07c49c33-2172-4c16-abbb-067d530e6ab1)
![image](https://github.com/user-attachments/assets/adbbffc1-12cf-42e0-84b8-79f020a91e7c)

The bookmarks are tied directly to the notifications. If some information (membership prices, phone number, name, working hours, address, etc) regarding the bookmarked gym has been changed, each user that has this gym as bookmarked will receive a corresponding generic notification like "Some information about gym X has been changed"

### Notifications
Notifications can be accessed by clicking on the bell button in the header

![image](https://github.com/user-attachments/assets/dc1b6b99-3a93-40a4-99ae-e10ef01d7c94)

Notifications can be opened on any page. It is a small hovering area next to the button that shows all the notifications available for the user, both read and unread.

![image](https://github.com/user-attachments/assets/3cf798ef-8294-435c-a19f-df25466a0a8e)

If the user has unread notifications, a corresponding number will be shown next to the bell icon

![image](https://github.com/user-attachments/assets/36b04b58-3945-4d5c-89ba-9b0e0652039c)

Upon clicking on the bell, the user sees the notifications and all the unread notifications are marked as read

![image](https://github.com/user-attachments/assets/44dc6cd2-f578-4131-ada9-b55166c0e076)

### Requests history
The user has an opportunity to browse through all the past recommendation requests that were made by this account in the past. To do so, the user should navigate to the history page and the topmost section on that page will contain a list of past requests if any

![image](https://github.com/user-attachments/assets/807168eb-1664-4a84-bd5e-0cbaba9abc4e)
![image](https://github.com/user-attachments/assets/6b0d4531-dae2-49eb-beef-e109bf9c088b)

Requests are sorted from the most recent ones to the older ones and contain information about requests provided in the preferences upon submission.  
It is possible to assign a specific name to each of the requests. To do so the "Edit" button of the respective request should be pressed, which will trigger the appearance of the input field in the place of the name.

![image](https://github.com/user-attachments/assets/b2efb4b5-3561-437e-b172-86f7f27bca9f)

The user can type any name in the input, but the name must be unique for the requests of this specific user. This means the same user account can't have multiple requests with the same name  
The user always has the option to cancel the changes by pressing the cancel button. In this case all unsaved changes will be discarded.

![image](https://github.com/user-attachments/assets/03dc9388-32d7-49bd-b694-f372b032643c)
![image](https://github.com/user-attachments/assets/939e07bf-99f7-42d8-915d-8b7e75ddb90e)
![image](https://github.com/user-attachments/assets/a9870c3a-b801-4182-b9f0-b932cc625c82)

If the user wants to store the new name, the "Save" button should be pressed. The success status of this action will be shown via a toaster message and upon success the name of the request will be updated

![image](https://github.com/user-attachments/assets/326f7d47-d2c5-4aa5-bb2b-3379d20fd2bd)
![image](https://github.com/user-attachments/assets/f2113268-d41d-47ad-8cba-6fdb179563aa)

It is possible to search for the requests by their name in order to find the needed requests quicker. The search is case-insensitive

![image](https://github.com/user-attachments/assets/c3e3565d-bfc2-4974-8c86-02ba4a6d82e4)
![image](https://github.com/user-attachments/assets/322c8beb-d220-4cb1-a79a-094bd5dfeea3)
![image](https://github.com/user-attachments/assets/4698e89b-c8b2-4cff-a3e4-2979ccb39490)

Upon clicking on the request, all the recommendations calculated in this request will be shown in a separate tab

![image](https://github.com/user-attachments/assets/b95c6628-890d-4a70-8968-a59a22d8d1e6)
![image](https://github.com/user-attachments/assets/9fe67d9d-ac34-4d5d-b7a7-6f7badd8a075)

## Gym accounts

The unique functionalities of gym accounts are requesting ownerships of the gyms and managing gyms

![image](https://github.com/user-attachments/assets/e85924ce-4812-4882-bc02-026b1850de25)

### Requesting gym's ownership

Only gym accounts have permission to edit gym-related information including adding membership prices. But in order to do so, the gym must be in the ownership of a gym account, and this gym account will be the only account that can update this gym's information.  
The ownership requests are approved or rejected by gym accounts

In order to request management of a gym account, the gym account user should go to the gym page and press the "Add" button

![image](https://github.com/user-attachments/assets/2e787a81-82e6-484e-916d-d2b1dee34bb2)

The following page will be open. On the left-hand side, there is an area of pending ownership requests submitted by the gym account. On the right-hand side, there is a "Get your current location" button and a map

![image](https://github.com/user-attachments/assets/36ff17e9-d32e-4c22-acc4-a7565267b5dc)

Selecting the location on the map will trigger the retrieval of the gyms for the city the selected location belongs to from the database or from the Google API if no gyms are found. It is enough to click anywhere within the city in order to retrieve all the gyms for that city  
The green markers represent the gyms the current account has pending ownership requests for, the purple ones are all the gyms for which the gym can submit ownership requests, and the red ones are all the gyms that are already owned.

![image](https://github.com/user-attachments/assets/b49e50cc-0419-4381-b229-7b4838391d4d)

To request the ownership request, the user should click on one of the purple markers. This will trigger a hovering window with a "Request ownership" button in the top part of the window appearing over the selected marker

![image](https://github.com/user-attachments/assets/07be33bb-ce3c-42a4-a81a-1ad0fed70b8e)

Clicking on the button will trigger the process of sending the ownership request, and upon success the marker will be coloured green, the button will be substituted with the text "You have requested the ownership" and a card with the gym will be added to the left-side area of pending requests

![image](https://github.com/user-attachments/assets/1e6995ab-22ac-472a-85c1-821879acbf1b)
![image](https://github.com/user-attachments/assets/9f3eff37-3fea-4a8d-98df-bd0fc9dbb4b4)

The pending request can be resolved in two ways  
* an admin account accepts or rejects the response  
* The pending request is withdrawn by the gym account that submitted it

In order to withdraw the request on the aforementioned page, the user should click on the cross icon of the respective gym. A pop-up window will appear that will ask the user to confirm his/her action.  
If the user presses "Cancel", the ownership request remains unaffected. If the user presses "Yes", the ownership request removal is initiated, the success status message is shown to the user via toaster and upon success the marker of the gym on the map will become purple, the "Request ownership" button will be available in the hovering window and the card will be removed from the left-hand side area

![image](https://github.com/user-attachments/assets/9adfcf04-0151-4f16-8b7b-b5d100f4b75e)
![image](https://github.com/user-attachments/assets/fdcb997a-291e-49ca-baa2-37a8632dc0a6)

It is also possible to see a list of all requests, both pending and accepted/rejected. To do so the user should navigate to the page "Gyms" and click on the "Requests" button. This will open a modal window with the list of all requests submitted by the user. The cancelled requests are not shown in this list as they are removed from the database completely

![image](https://github.com/user-attachments/assets/392f81aa-eef4-49de-9ace-48a4dc775d3f)
![image](https://github.com/user-attachments/assets/54419932-eb00-450e-943b-3df4f44df3b8)

It is also possible to withdraw the pending requests by clicking on the "Cancel the ownership request" button next to the corresponding request. The withdrawal process is exactly the same as described a couple of paragraphs above

![image](https://github.com/user-attachments/assets/4442d0b4-5beb-4b82-a83d-f46ec258a718)
![image](https://github.com/user-attachments/assets/0113191a-fd22-4266-96c9-503ac288b563)
![image](https://github.com/user-attachments/assets/4302cd79-b943-4dcc-8563-94d60c7e91ac)

### Managing gym
The list of the gyms that are currently under the management of the gym account is present on the gyms page

![image](https://github.com/user-attachments/assets/7a923c76-449b-434b-9aa8-714234f3e3d4)
![image](https://github.com/user-attachments/assets/56ba7483-c454-493c-b2be-27ba9c917741)

Each gym is represented as a card, and two types of actions are available for the managed gyms: editing and detachment

In order to edit information about the gym, it is necessary to press the "Edit" button, which will trigger a modal window with the form opening

![image](https://github.com/user-attachments/assets/9fdc5860-4160-4cdd-ab5a-e42e4701df73)
![image](https://github.com/user-attachments/assets/0f5902e2-6c8f-422f-a9ca-9442bc8fd7bf)

The user needs to change the desired fields and press the "Save" button in order to store the values in the database. The success status of the storage attempt will be shown to the user via a toaster message and upon success information in the card will be updated

![image](https://github.com/user-attachments/assets/0ac25531-c203-4544-89f4-90843c524106)
![image](https://github.com/user-attachments/assets/4a081b85-c24c-4f6e-938b-c980ea31c70a)
![image](https://github.com/user-attachments/assets/53c9633a-2007-4b8f-b4d6-14e5be859fcc)

If the modal window is closed without pressing the "Save" button, all the unsaved changes will be discarded

![image](https://github.com/user-attachments/assets/953be60d-a99d-4a49-b730-4f719848e854)
![image](https://github.com/user-attachments/assets/81c1e365-da24-42f1-95af-f3adf5b2cd9f)
![image](https://github.com/user-attachments/assets/ed06c9b3-43dd-417f-bc44-130d03caf906)

The working hours will be shown for all the days regardless of the presence or the absence of the information for the day. If the gym is closed on a specific weekday, both of the fields will be empty. In the same way, it is possible to mark the weekday as a non-working one: both of the time fields for the corresponding weekday must be emptied in the form

![image](https://github.com/user-attachments/assets/6ac58c5d-61a2-43c2-a5b1-d0f83e8f53ff)
![image](https://github.com/user-attachments/assets/f046285c-29e8-4155-8316-58c55b3ff60c)
![image](https://github.com/user-attachments/assets/2f2000ff-538e-4fe8-99b8-4f164d675d0b)
![image](https://github.com/user-attachments/assets/94518328-8050-4b5b-beee-433af84d0671)
![image](https://github.com/user-attachments/assets/fe1fbc5a-6d1d-422b-a919-295ede1466bc)

For the detachment of the gym, it is necessary to press the "Remove from management" icon, which will trigger the confirmation window to appear

![image](https://github.com/user-attachments/assets/c322b512-3345-43b6-978d-0dafded5efd3)
![image](https://github.com/user-attachments/assets/51ac7067-eef8-436e-a829-f4d2b1aaaa40)

Pressing cancel will abort the detachment procedure. Pressing okay will attempt to detach the gym from the gym account and upon success the card of the gym will disappear from the list of the gyms in the account and the user will no longer be able to change any data related to this gym. It is, however, possible to immediately request the ownership of the same gym, but the procedure in this case will be standard - an admin account would have to accept the request before the gym account can manage the gym again.

![image](https://github.com/user-attachments/assets/92a49ac9-bdf2-43fe-8fdc-458e26bd5fb9)

## Admin accounts
The unique functionalities related to the admin accounts are replying to ownership requests and creating other admin and gym accounts

### Replying to ownership requests
In order to get to the list of unanswered ownership requests, the user should go to the ownership requests page

![image](https://github.com/user-attachments/assets/bce4e73d-5cc2-4177-a412-26b9140ac088)
![image](https://github.com/user-attachments/assets/f8ee20db-4d3c-4919-8e2c-c388be4117af)

The requests are grouped by the gyms and the number of unanswered requests is shown. In order to reply to the request, it is necessary to click on the respective accordion

![image](https://github.com/user-attachments/assets/e1765bf7-f242-4379-8b38-161d47dd4748)

The admin account does not have to make a decision regarding any gym right away. For example, the admin may want to get some point across by leaving a message for the specific request in order to communicate with the respective gym account owner.  
In that case, the message field should be filled in for the respective request and the "Save" icon should be pressed.

![image](https://github.com/user-attachments/assets/cd72441b-0e78-4f75-8931-d784a704f10b)

If the admin account is ready to make the decision, it should be chosen in the respective selector field. The available options are "Approved" and "Rejected". Analogously, the save button should be pressed, and upon success, the request will disappear from the list of unanswered requests. If there are no more requests for the gym, the whole accordion is also removed from the page

![image](https://github.com/user-attachments/assets/d8e8d74b-b357-4ba6-9953-0a80356a942e)
![image](https://github.com/user-attachments/assets/9a1c2c94-e9f4-4ab0-a04b-fb1b77121b62)

If there are more than two requests for the same gym, accepting one of them automatically rejects others regardless of the number of requests

## Creating accounts
On the same page, a create account button can be found. Clicking on it triggers a modal window with the form very similar to the user's sign-up form - the only difference is the selector field with the type of account

![image](https://github.com/user-attachments/assets/a91afc92-5355-4167-b933-d34a59619c6a)
![image](https://github.com/user-attachments/assets/d6ad7194-af70-4964-9859-2b88f9ca913d)

The requirements for the fields are exactly the same as for the aforementioned signed-up form. Submitting the form creates an account of the selected type with the necessity for the confirmation link sent to the email to be clicked upon for the account to become active. From that moment onwards the admin account can't affect the account that it created


