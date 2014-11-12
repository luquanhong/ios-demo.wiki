
1. 根据UILabel中文字的长度设置UILabel长度

```c
    CGRect tipsFrame = _tipsLabel.frame;
    NSString *tips = IntlLocalizedString(@"I have read the user agreement", nil);
    CGSize size = [tips sizeWithFont:_tipsLabel.font constrainedToSize:
                   CGSizeMake(MAXFLOAT, _tipsLabel.frame.size.height)];
    [_tipsLabel setFrame:CGRectMake(tipsFrame.origin.x, tipsFrame.origin.y, size.width, tipsFrame.size.height)];
    [_tipsLabel setText:tips];

```