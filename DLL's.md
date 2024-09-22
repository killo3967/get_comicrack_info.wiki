|          NameSpace                          |                      Class                                       |   Type     |      Name      |                            
                                                                   Prameters                                                                                               
                                         | Return |  Access |
|---------------------------------------------|------------------------------------------------------------------|------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------|    
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || BlendAnimation || oldPage (int32), oldConfig (ImageDisplayControl+DisplayOutputConfig), blender (ComicDisplayControl+BlendAnimationHandler), mode (ComicDisplayControl+BlendAnimationMode) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || BlendAnimation || oldPage (int32), oldConfig (ImageDisplayControl+DisplayOutputConfig) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || FadeInBlending || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || PageForward || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || PageBackward || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ScrollToLeftBlending || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ScrollToRightBlending || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ScrollToBottomBlending || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ScrollToTopBlending || hr (IBitmapRenderer), oldPage (int32), oldOut (ImageDisplayControl+DisplayOutput), display (ImageDisplayControl+DisplayOutput), percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || GetImage || page (int32), withCaching (bool) || cYo.Common.ComponentModel.IItemLock`1[cYo.Projects.ComicRack.Engine.IO.PageImage]
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || CreatePageImage ||  || System.Drawing.Bitmap
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || DisplayOpenMessage ||  || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || RenderScene || gr (Graphics), output (ImageDisplayControl+DisplayOutput) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ClientToImage || pt (Point), withOffset (bool) || System.Drawing.Point
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ClientToImage || output (ImageDisplayControl+DisplayOutput), pt (Point), withOffset (bool) || System.Drawing.Point
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || MovePartDown || percent (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || MovePart || offset (Point) || bool
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || DisplayPart || ptd (PartPageToDisplay) || bool
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || GetState ||  || object
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || Animate || state1 (object), state2 (object), time (int32) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || Animate || animate (Single]), time (int32) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || SetRenderer || hardware (bool) || bool
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || ZoomTo || location (Point), zoom (Single) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || GestureHitTest || pt (Point) || cYo.Projects.ComicRack.Engine.Display.Forms.ImageDisplayControl+GestureArea
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || FlipDisplayOption || mask (ImageDisplayOptions) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || SetDisplayOption || mask (ImageDisplayOptions), on (bool) || void
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Method  || HasDisplayOption || mask (ImageDisplayOptions) || bool
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PreCache ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || NavigationOverlayVisible ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PagePool ||  || cYo.Projects.ComicRack.Engine.IO.Cache.IPagePool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ThumbnailPool ||  || cYo.Projects.ComicRack.Engine.IO.Cache.IThumbnailPool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Book ||  || cYo.Projects.ComicRack.Engine.ComicBookNavigator || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || BlindOut ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ShowStatusMessage ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || LeftRightMovementReversed ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PageLayout ||  || cYo.Projects.ComicRack.Engine.Display.PageLayoutMode || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || MagnifierVisible ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoHideMagnifier ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoMagnifier ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || RealisticPages ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || VisibleInfoOverlays ||  || cYo.Projects.ComicRack.Engine.Display.InfoOverlays || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PageTransitionEffect ||  || cYo.Projects.ComicRack.Engine.Display.PageTransitionEffect || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Blender ||  || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl+BlendAnimationHandler || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || DisableBlending ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || SoftwareFiltering ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsFlipped ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsMovementFlipped ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || BlendWhilePaging ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || MagnifierStyle ||  || cYo.Projects.ComicRack.Engine.Display.MagnifierStyle || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PaperTexture ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsValid ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || DisplayHash ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CurrentPage ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CurrentMousePage ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || TwoPageDisplay ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ShouldPagingBlend ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PageScrollingTime ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsDoubleImage ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsHardwareRenderer ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || SmoothScrolling ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageFitMode ||  || cYo.Projects.ComicRack.Engine.Display.ImageFitMode || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageFitOnlyIfOversized ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || RightToLeftReading ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || RightToLeftReadingMode ||  || cYo.Projects.ComicRack.Engine.Display.RightToLeftReadingMode || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || TwoPageNavigation ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageVisiblePart ||  || cYo.Projects.ComicRack.Engine.ImagePartInfo || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || PageMargin ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImagePartCount ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageDisplayOptions ||  || cYo.Projects.ComicRack.Engine.Display.ImageDisplayOptions || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageBackgroundMode ||  || cYo.Projects.ComicRack.Engine.Display.ImageBackgroundMode || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || BackgroundTexture ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageRotation ||  || cYo.Common.Drawing.ImageRotation || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ImageAutoRotate ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoHideCursorDelay ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoHideCursor ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || DisplayChangeAnimation ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || FlowingMouseScrolling ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || DisableHardwareAcceleration ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ClipToDestination ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CurrentImageRotation ||  || cYo.Common.Drawing.ImageRotation || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || FullImageVisible ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || MouseActionHappened ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || HardwareFiltering ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoScroll ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AccessibleDefaultActionDescription ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AccessibleDescription ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AccessibleName ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AllowDrop ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || AutoSize ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Bottom ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CanFocus ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CanSelect ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Capture ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CausesValidation ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || CompanyName ||  || str || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ContainsFocus ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Created ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || DeviceDpi ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsDisposed ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Disposing ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Enabled ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Focused ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || HasChildren ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Height ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsHandleCreated ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || InvokeRequired ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsAccessible ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || IsMirrored ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Left ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Name ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ProductName ||  || str || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || ProductVersion ||  || str || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || RecreatingHandle ||  || bool || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Right ||  || int32 || get
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || TabIndex ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || TabStop ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Tag ||  || object || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Text ||  || str || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Top ||  || int32 || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || UseWaitCursor ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Visible ||  || bool || get/set
|-
| cYo.Projects.ComicRack.Engine.Display.Forms || cYo.Projects.ComicRack.Engine.Display.Forms.ComicDisplayControl ||  Propierty  || Width ||  || int32 || get/set

