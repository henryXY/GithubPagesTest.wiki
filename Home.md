/**
 * Interface classes for the Top view
 */
public interface TopView {

    /**
     * Initialize the view.
     * 
     * e.g. the facade-pattern method for handling all Actionbar settings
     */
    void initViews();

    /**
     * Open {@link DatePickerDialog}
     */
    void openDatePickerDialog();

    /**
     * Start ListActivity
     */
    void startListActivity();
}

public class TopActivity extends Activity implements TopView {

  // here we use ButterKnife to inject views
  /**
   * Calendar Title
   */
  @Bind(R.id.calendar_title)
  TextView mCalendarTitle;

  private TopPresenter mTopPresenter;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_top);
      ButterKnife.bind(this);

      // Save TopPresenter instance in a meber variable field
      mTopPresenter = new TopPresenter();
      mTopPresenter.onCreate(this);
  }

  /*
   * Overrides method from the {@link TopView} interfaces
   */

  @Override
  public void initViews() {
      // Actionbar settins

      // set event listeners
  }

  @Override
  public void openDatePickerDialog() {
      DatePickerFragment.newInstance().show(getSupportFragmentManager(),
              DatePickerFragment.TAG);

      // do not write logic here... all logic must be passed to the Presenter
      mTopPresenter.updateCalendarDate();
  }

  @Override
  public void startListActivity() {
      startActivity(new Intent(this, ListActivity.class));
  }
}

public class TopPresenter {

    @Nullable
    private TopView mView;

    private TopUseCase mUseCase;

    public TopPresenter() {
      mUseCase = new TopUseCase();
    }

    public void onCreate(@NonNull TopView topView) {
        mView = topView;

        // here you call View's implemented methods
        mView.initViews();
    }

    public void updateCalendarDate() {
        // do not forget to return if view instances is null
        if (mView == null) {
            return;
        }

        // here logic comes
        String dateToDisplay = mUseCase.getDateToDisplay(mContext.getResources());
        mView.updateCalendarDate(dateToDisplay);

        // here you save date, and this logic is hidden in UseCase class
        mUseCase.saveCalendarDate();
    }
}