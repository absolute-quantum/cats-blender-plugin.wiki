## 5-Minute Twistbones

![](assets/twistbones.gif)

![](assets/twistbones2.gif)
### What are twistbones?

Twistbones are a way in animation to prevent joints from shrinking/distorting, by telling geometry near the joint to _twist_ when the next bone down the line does.

_This guide is exhaustive about the steps needed, but it really shouldn't take you longer than a minute or two._

[Original tutorial by Xiexe!](https://web.archive.org/web/20211014084533/https://vrcat.club/threads/tutorial-guide-twist-bones-what-are-they-and-how-do-you-use-them.3622/)

### Step one: Blender

With CATS, creating twistbones is pretty much instant. Simply select your armature:

![](assets/markdown-img-paste-20220124224243925.png)

Switch to Edit mode with Tab:

![](assets/markdown-img-paste-20220124224302439.png)

Select any bones you wish to improve (generally, upper/lower arms/legs):

![](assets/markdown-img-paste-20220124224431680.png)

Hit 'Generate Twistbones' in the Model Options panel (you'll need to expand it out):

![](assets/markdown-img-paste-20220124224826824.png)

(optionally, do the same again for both of the upper leg bones, but have 'Generate Upperhalf' checked.)

Export as usual!

### Step two: Unity

We need to restrain the motion of the the new bones to follow the next down the line (or, for upper twist bones, the twisted-bone's parent).

Find your model's twistbones under the armature, and select one:

![](assets/markdown-img-paste-20220124225158992.png)

Add a new component, search for 'Rotation constraint':

![](assets/markdown-img-paste-2022012422524218.png)

Press the '+' to add a constraint source, and click and drag the next bone down to it (it will be next to your twist bone in the hierarchy, e.g. 'Wrist.L' for '~Arm.l_Twist'):

![](assets/markdown-img-paste-20220124225431208.png)

For UpperTwist bones, you'll need to select the twistbone's parent's _parent_, to get the correct rotation dampening:

![](assets/markdown-img-paste-20220124225650334.png)

Now we need to set the twist bone's settings. '0.5' is a pretty good starting point for the Weight, e.g. 50% as much rotation as the next bone. Click 'Activate', tab out Constraint Settings, and uncheck X and Z (unity's Y axis is the up/down, the others just control regular rotation):

![](assets/markdown-img-paste-20220124225932274.png)

Repeat for the other bones and... that's it! You're done! Upload it and you can see it in action in VRChat!

_Hint: to save some time, create a rotation constraint and only add a source slot/set weight/uncheck 'x' and 'z'. In the upper right corner of the component, click the drop down and 'Copy Component'. Then for each bone 'Paste Component as New', drop on the source, and hit 'Activate'._

_Note, constraints are currently not supported on Quest, so twistbones won't work on the platform. They won't cause problems though!_
