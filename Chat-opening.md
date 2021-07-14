- [Chat opening using Push method in code](#user-content-Chat-opening-using-Push-method-in-code)
- [Chat opening using Present method in code](#user-content-Chat-opening-using-Present-method-in-code)
- [Chat opening using Show method in Storyboard](#user-content-Chat-opening-using-Show-method-in-Storyboard)
- [Integration in UITabBarController tab in code](#user-content-Integration-in-UITabBarController-tab-in-code)
- [Integration in UITabBarController tab in Storyboard](#user-content-Integration-in-UITabBarController-tab-in-Storyboard)

### Examples in demo project

All chat opening options are implemented using `Objective-C` и `Swift` in the corresponding examples in `IntegrationsViewController` class

### Chat opening using Push method in code

Chat opening using Push method in current  `UINavigationController`

<details open><summary>Swift</summary>

```swift
let vc = Threads.threads().chatViewController(with: attributes)
navigationController?.pushViewController(vc, animated: true)

``` 
</details>

<details><summary>Objective-C</summary>

```objective-c
UIViewController *vc = [[Threads threads] chatViewControllerWithAttributes:attributes];
[self.navigationController pushViewController:vc animated:YES];

``` 

</details>

### Chat opening using Present method in code

Under this method you need to put a chat into `UINavigationController`

<details open><summary>Swift</summary>

```swift
let vc = Threads.threads().chatViewController(with: attributes)
let nc = UINavigationController(rootViewController: vc)
present(nc, animated: true, completion: nil)

``` 
</details>

<details><summary>Objective-C</summary>

```objective-c
UIViewController *vc = [[Threads threads] chatViewControllerWithAttributes:attributes];
UINavigationController *nc = [[UINavigationController alloc] initWithRootViewController:chatViewController];
[self presentViewController:nc animated:YES completion:nil];

``` 

</details>

### Chat opening using Show method in Storyboard

To open a chat using Show method (e.g. Push) you need to:
1. Create a descendant of `ChatNavigationController` from `UINavigationController`
2. Set the created class as  `Custom Class` for the required scene of `UINavigationController` in Storyboard.
3. Create a `Segue` connection to the created scene of `ChatNavigationController`.

Example of implementation of `ChatNavigationController `:

<details open><summary>Swift</summary>

```swift
class ChatNavigationController.m: UINavigationController {

    override func viewDidLoad() {
        super.viewDidLoad()

        self.viewControllers = [self.getChatViewController()]
    }
    
    func getAttributes() -> THRAttributes {
        let attributes = THRAttributes()
        attributes.showWaitingForSpecialistProgress = false
        return attributes
    }
    
    func getChatViewController() -> UIViewController {
        let attributes = getAttributes()
        let chatViewController = Threads.threads().chatViewController(with: attributes)
        return chatViewController
    }

}

``` 
</details>

<details><summary>Objective-C</summary>

```objective-c
// ChatNavigationController.h

@interface ChatNavigationController.m : UINavigationController

@end

// ChatNavigationController.m

@implementation ChatNavigationController.m

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.viewControllers = @[[self getChatViewController]];
}

- (THRAttributes *)getAttributes {
    THRAttributes *attributes = [[THRAttributes alloc] init];
    attributes.showWaitingForSpecialistProgress = NO;
    return attributes;
}

- (UIViewController *)getChatViewController {
    THRAttributes *attributes = [self getAttributes];
    UIViewController *vc = [[Threads threads] chatViewControllerWithAttributes:attributes];
    return vc;
}

@end

``` 

</details>

### Integration in UITabBarController tab in code

Integration method is similar to [chat opening using Present method](#chat-opening-using-Present-method) since you need to put a chat into  `UINavigationController`.

<details open><summary>Swift</summary>

```swift
let vc = Threads.threads().chatViewController(with: attributes)
        
let nc = UINavigationController(rootViewController: chatViewController)
nc.tabBarItem = UITabBarItem(title: NSLocalizedString("Chat", comment: ""), image: UIImage(named: "tabBarItemChat"), tag: 0)
    
let tabBarController = UITabBarController()
tabBarController.viewControllers = [nc]
```
</details>

<details><summary>Objective-C</summary>

```objective-c
UIViewController *vc = [[Threads threads] chatViewControllerWithAttributes:attributes];

UINavigationController *nc = [[UINavigationController alloc] initWithRootViewController:vc];
nc.tabBarItem = [[UITabBarItem alloc] initWithTitle:NSLocalizedString(@"Chat", "") image:[UIImage imageNamed:@"tabBarItemChat"] tag:0];
    
UITabBarController *tabBarController = [[UITabBarController alloc] init];
tabBarController.viewControllers = @[nc];

``` 

</details>

### Integration in UITabBarController tab in Storyboard

To integrate a chat as a tab through `Storyboard`, we need a `ChatNavigationController` from [Chat opening using Show method in Storyboard](Chat-opening-using-Show-method-in-Storyboard).  
1. Create a scene of  `UINavigationController`
2. Set the `Custom Class` - `ChatNavigationController`, 
3. Create `viewControllers` connection from `UITabBarController` to `ChatNavigationController`