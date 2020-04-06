# Sweetalert2 Angular Unit Testing
Writing unit testcases w.r.t sweetalert2 is as easy and handy task as sweetalert2 model popups in angular.

### Verify visibility of Popup
```
showBasicMessage() {
    Swal('Message for testing');
}
```
* Swal.isVisible() determines if modal is shown.
* Swal.clickConfirm() helps us to click on confirm/Yes/Ok button programmatically.
```
it('should show basic message', (done) => {
    component.showBasicMessage();
    setTimeout(() => {
      expect(Swal.isVisible()).toBeTruthy();
      Swal.clickConfirm();
      done();
    });
  });
```
### Verify message title and description
```
showBasicMessage() {
    Swal(
      'The Internet?',
      'That thing is still around?'
    );
  }
```
* Swal.getTitle() returns the message title.
* Swal.getContent() returns message content/description.
```
it('should show title and content', (done) => {
    component.showBasicMessage();
    setTimeout(() => {
      expect(Swal.getTitle().textContent).toEqual('The Internet?');
      expect(Swal.getContent().textContent).toEqual('That thing is still around?');
      Swal.clickConfirm();
      done();
    });
  });
```
### Verify execution of task on click Confirmation button 
```
deleteLocalItems(itemId) {
    Swal({
      titleText: 'Are you sure to delete item?',
      confirmButtonText: 'Yes',
      cancelButtonText: 'No',
      showCancelButton: true
    }).then((result) => {
      if (result.value !== undefined && result.value) {
        const item = this.items.find(i => i.id === itemId);
        this.items.splice(this.items.indexOf(item), 1);
      }
    });
  }
```
Use Swal.clickConfirm() to click on Confirm button programmatically and after that put your expect in setTimeout.
```
it('should delete item on confirmation', (done) => {
    component.items = [
      { id: '1001', name: 'Product 1'},
      { id: '1002', name: 'Product 2'},
      { id: '1003', name: 'Product 3'},
      { id: '1004', name: 'Product 4'}];

    component.deleteLocalItems('1003');
    expect(Swal.isVisible()).toBeTruthy();
    expect(Swal.getTitle().textContent).toEqual('Are you sure to delete item?');
    Swal.clickConfirm();
    setTimeout(() => {
      expect(component.items.length).toEqual(3);
      done();
    });
  });

it('should not delete item on confirmation dismiss', (done) => {
    component.items = [
      { id: '1001', name: 'Product 1'},
      { id: '1002', name: 'Product 2'},
      { id: '1003', name: 'Product 3'},
      { id: '1004', name: 'Product 4'}];

    component.deleteLocalItems('1004');
    expect(Swal.isVisible()).toBeTruthy();
    expect(Swal.getTitle().textContent).toEqual('Are you sure to delete item?');
    Swal.clickCancel();
    setTimeout(() => {
      expect(component.items.length).toEqual(4);
      done();
    });
  });
```
### Verify execution of task on click Confirmation button 
```
deleteItem(itemId) {
    Swal({
      titleText: 'Are you sure to delete item?',
      confirmButtonText: 'Yes',
      cancelButtonText: 'No',
      showCancelButton: true
    }).then((result) => {
      if (result.value !== undefined && result.value) {
        this.itemService.deleteItem(itemId);
      }
    });
  }
```
Use Swal.clickConfirm() to click on Confirm button programmatically and after that put your expect in setTimeout.
```
it('should call api to delete item on confirmation', (done) => {
    component.deleteItem('1004');
    expect(Swal.isVisible()).toBeTruthy();
    expect(Swal.getTitle().textContent).toEqual('Are you sure to delete item?');
    Swal.clickConfirm();
    spyOn(itemService, 'deleteItem').and.returnValue(Observable.of({}));
    setTimeout(() => {
      expect(itemService.deleteItem).toHaveBeenCalledWith('1004');
      done();
    });
  });
```
### Verify that model popup is open for a particular time and closed after that
```
saveItem() {
    Swal({
      titleText: 'Item has been saved successfuly',
      timer: 5000
    });
  }
```
Can be tested as below
```
it('should call api to delete item on confirmation', (done) => {
    component.saveItem();
    expect(Swal.isVisible()).toBeTruthy();
    expect(Swal.getTitle().textContent).toEqual('Item has been saved successfuly');
    spyOn(itemService, 'deleteItem').and.returnValue(Observable.of({}));
    setTimeout(() => {
      expect(Swal.isVisible()).toBeTruthy();
    }, 1000);
    setTimeout(() => {
      expect(Swal.isVisible()).toBeFalsy();
      done();
    }, 2500);
  });
```