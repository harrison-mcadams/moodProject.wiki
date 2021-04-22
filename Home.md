Welcome to the moodProject wiki!

# Set-Up:
Automating the mood querying takes a couple of different steps:
1) Create a gmail account
2) Automate sending, retrieval, and parsing of emails from that gmail account
3) Analyze the data

## 1) Create a gmail account
Straightforward. Certain configurations will be necessary to make gmail play nice with the client described below.

## 2) Automate sending and retrieval of emails from that gmail account
## We used a dedicated, always-internet-connected server for this.
* Install msmptm, and configure it to work with your new gmail account
* Set up crontab to automatically use msmptm to send daily mood query email. Our crontab looks as follows:

`00 20 * * * echo "Subject: Please rate your mood from today on a scale of 0-10." | /usr/local/bin/msmtp -a gmail YOUREMAILADDRESS@gmail.com`

`00 00 * * * /usr/local/bin/getmail`

`00 01 * * * bash /Users/USERNAME/parseEmail.sh`

Here, the first line sends the mood query email at 8 PM nightly using msmtp. The second line instructs the server to retrieve email daily at midnight. The third line is the daily command to parse the contents of the emails extract date, mood, and comments in CSV format (our version of parseEmail.sh is included in our repo).

### 3) Analyze the data: 
Check out the rest of the repo