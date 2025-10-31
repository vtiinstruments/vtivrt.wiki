We have two user utilities which clients use : vtivrt and jsonrest.

 

jsonrest - is used for decoding the rest protocol

vtivrt : is to put into the datastream of vrt (vita radio transport)

 

Example for vtivrt user utility

 

Releasing :

source code from trunk: http://10.219.116.240/svn/user_utilities/vtivrt/trunk/ , tag it from here and upload the changed files to github, tag it in github and push the releases to pypi and readthedocs

 

You can see this automation under https://github.com/VTI-Ametek/vtivrt/blob/main/.github/workflows/python-publish.yml

 

It uses a Password Token for releasing ( look at line 39 of .ymlL script)

this token is generated from PYPI from the locaiton https://pypi.org/manage/project/vtivrt/settings/ and click create token for vtivrt  : and we paste it into https://github.com/VTI-Ametek/vtivrt/settings/secrets/actions by clicking new repository token. YOU NEED NOT DO THAT NOW AS it will create a new TOKEN (  currently let PYPI_API_TOKEN be non touched)

 

For new releases, you can https://github.com/VTI-Ametek/vtivrt/releases choose a release number and choose a tag or release with a number and release it.

 

There is a webhook which is placed at https://github.com/VTI-Ametek/vtivrt/settings/hooks

 

if you do not know how to publish the documentation page, you can find it here. me

https://docs.readthedocs.com/platform/latest/tutorial/index.html

 

it then would publish the documentation at https://vtivrt.readthedocs.io/en/latest/ (check the links on the left)

 

so for read the docs: go to https://about.readthedocs.com/ and login

click the community edition: login through github

if you want to change the maintainer : click the project >> settings >> maintainer and add/delete a maintainer

 

 

all the above content goes with the same to jsonrest : http://orion/svn/user_utilities/jsonrest/

