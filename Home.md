Welcome to the moodProject wiki!

# Use:
Each day, you log your mood by responding to an email automatically sent to you at a time of your choosing. These responses can include a numerical mood rating as well as associated comments (think journal entry, or something that allows your to look up dates associated with specific keywords).

# Set-Up:
Automating the mood querying takes a couple of different steps:
1) Create a gmail account
2) Automate sending, retrieval, and parsing of emails from that gmail account
3) Collect and analyze the data

## 1) Create a gmail account
Straightforward. Certain configurations will be necessary to make gmail play nice with the client described below.
Specifically you will need to 1) turn on two-step verification and 2) create a device-specific password

## 2) Automate sending and retrieval of emails from that gmail account
We used a dedicated, always-internet-connected server for this.
* Install msmtp, and configure it to work with your new gmail account
* Install getmail, and configure it to work with the gmail account
* Set up crontab to automatically use msmtp to send daily mood query email via the command `crontab -e` in terminal. Our crontab looks as follows:

`00 20 * * * echo "Subject: Please rate your mood from today on a scale of 0-10." | /usr/local/bin/msmtp -a gmail YOUREMAILADDRESS@gmail.com`

`00 00 * * * /usr/local/bin/getmail`

`00 01 * * * bash /Users/USERNAME/parseEmail.sh`

Here, the first line sends the mood query email at 8 PM nightly using msmtp. The second line instructs the server to retrieve email daily at midnight. The third line is the daily command to parse the contents of the emails in order to extract date, mood, and comments in CSV format (our version of parseEmail.sh is included in our repo).

### 3) Collect and analyze the data: 
The parsing routine is expecting email responses in the same basic format: your numerical mood rating (we used a 0-10 scale and allowed decimal places) followed by a single period, with the rest of the contents of the reply being stored as the day's comment.
Check out the rest of the repo for our analysis code.