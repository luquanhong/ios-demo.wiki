webview的形式
分享到facebook：
 self.musicShareStr = [NSString stringWithFormat:@"http://www.facebook.com/sharer.php?m2w&s=100&p[title]=%@&p[summary]=%@&p[url]=%@&p[images][0]=%@",self.shareName,@"",urlString,self.shareImgStr];
分享到twitter：
self.musicShareStr = [NSString stringWithFormat:@"https://twitter.com/intent/tweet?&text=%@&url=%@",self.smsContent,urlStr1];


cookie清除 
`            NSHTTPCookie *cookie;`
            `NSHTTPCookieStorage *storage = [NSHTTPCookieStorage sharedHTTPCookieStorage];`
            `for (cookie in [storage cookies])`
            `{`
                `[storage deleteCookie:cookie];`
            `}`

 缓存  清除
            [[NSURLCache sharedURLCache] removeAllCachedResponses];