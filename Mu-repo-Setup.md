
#Mu Configuration

##Installing
Requirements

Python 2.5+, 3.2+
git 1.7.11+ (executable must be in your path. Make sure at least git stash -u works)
WinMerge (optional, for diffing, Windows)
pywin32 for lines coloring (Windows).

 scoop install python
 pip install pywin32
 scoop install winmerge
 pip install mu-repo
 mu set-var serial=false

###Adding repo
	mu register "Documents\Project3\RideForce\rideshare-client" "Documents\Project3\RideForce\rideshare-discovery-service" "Documents\Project3\RideForce\rideshare-gateway-service" "Documents\Project3\RideForce\rideshare-map-service" "Documents\Project3\RideForce\rideshare-matching-service" "Documents\Project3\RideForce\rideshare-user-service"

#Afterwards run mu list
	should see something like this:

		Tracked Repositories:

		Documents\Project3\RideForce\rideshare-client
		Documents\Project3\RideForce\rideshare-discovery-service
		Documents\Project3\RideForce\rideshare-gateway-service
		Documents\Project3\RideForce\rideshare-map-service
		Documents\Project3\RideForce\rideshare-matching-service
		Documents\Project3\RideForce\rideshare-user-service

###Using mu

#mu pull ( does a git pull)

  Documents\Project3\RideForce\rideshare-client : git pull
    Already up to date.

  Documents\Project3\RideForce\rideshare-discovery-service : git pull
    Already up to date.

  Documents\Project3\RideForce\rideshare-gateway-service : git pull
    Already up to date.

  Documents\Project3\RideForce\rideshare-map-service : git pull
    Already up to date.

  Documents\Project3\RideForce\rideshare-matching-service : git pull
    Already up to date.

  Documents\Project3\RideForce\rideshare-user-service : git pull
    Already up to date.

#mu upd (fetches changes for the current branch and compares the current branch with the fetched changes)

#mu sh <command line> (allows calling of any command line in registered repo)

#mu rb (stashes local changes, performs a rebase so that your current commited changes are put on top of incoming changes and then unstashes what has been stashed.)