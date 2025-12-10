//USER

package com.zoobooking.user.entity;


import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;
import org.springframework.web.servlet.handler.UserRoleAuthorizationInterceptor;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;


@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {


    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    @Column(nullable = false)
    private String firstName;

    @Column(nullable = false)
    private String LastName;


    @Column(nullable = false)
    private String email;


    @Column(unique = true, nullable = false)
    private String phone;


    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    private UserRoleAuthorizationInterceptor role ;

    @CreationTimestamp
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;


    // Связь с бронированиями (у одного пользователя много бронирований)
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Booking> bookings = new ArrayList<>();

    // Связь с животными (у одного пользователя может быть несколько животных)
    @OneToMany(mappedBy = "owner", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Animal> animals = new ArrayList<>();

    // Enum для ролей пользователя
    public enum UserRole {
        CLIENT,    // Обычный клиент
        ADMIN,     // Администратор
        EMPLOYEE   // Сотрудник зоогостиницы
    }
}

////
ROOM


package com.zoobooking.user.entity;


import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.antlr.v4.runtime.misc.NotNull;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "rooms")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Room {




        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long id;

       // @NotBlank(message = "Номер комнаты обязателен")
        @Column(unique = true, nullable = false)
        private String roomNumber;

     //   @NotBlank(message = "Тип комнаты обязателен")
        @Column(nullable = false)
        private String roomType; // Стандарт, люкс, вольер и т.д.

      //  @NotBlank(message = "Тип животного для комнаты обязателен")
        @Column(nullable = false)
        private String animalType; // Для собак, для кошек, для птиц и т.д.

      //  @NotNull(message = "Вместимость обязательна")
      //  @Min(value = 1, message = "Вместимость должна быть не менее 1")
        private Integer capacity; // Сколько животных может вместить

     //   @NotNull(message = "Размер обязателен")
     //   @Positive(message = "Размер должен быть положительным")
        private Double size; // Размер в квадратных метрах

        @Column(length = 1000)
        private String description; // Описание удобств

//        @NotNull(message = "Цена за сутки обязательна")
//        @Positive(message = "Цена должна быть положительной")
        private BigDecimal pricePerDay;
//
//        @NotNull(message = "Статус доступности обязателен")
        private Boolean isAvailable = true;

        // Связь с бронированиями (в одной комнате может быть много бронирований)
        @OneToMany(mappedBy = "room", cascade = CascadeType.ALL, orphanRemoval = true)
        private List<Booking> bookings = new ArrayList<>();

        // Метод для проверки доступности
        public boolean isRoomAvailable() {
            return isAvailable;
        }
    }


//////////BOOKINGS
package com.zoobooking.user.entity;


import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.antlr.v4.runtime.misc.NotNull;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "bookings")
@Data
@NoArgsConstructor
@AllArgsConstructor

public class Bookings {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotNull(message = "Дата начала обязательна")
    @Future(message = "Дата начала должна быть в будущем")
    private LocalDate startDate;

    @NotNull(message = "Дата окончания обязательна")
    @Future(message = "Дата окончания должна быть в будущем")
    private LocalDate endDate;

    @NotNull(message = "Общая стоимость обязательна")
    @Positive(message = "Стоимость должна быть положительной")
    private BigDecimal totalPrice;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private BookingStatus status = BookingStatus.PENDING;

    @Column(length = 1000)
    private String specialRequests; // Особые пожелания клиента

    @CreationTimestamp
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    private LocalDateTime updatedAt;

    // Связь с пользователем
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    // Связь с комнатой
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "room_id", nullable = false)
    private Room room;

    // Связь с животными (в одном бронировании может быть несколько животных)
    @ManyToMany
    @JoinTable(
            name = "booking_animals",
            joinColumns = @JoinColumn(name = "booking_id"),
            inverseJoinColumns = @JoinColumn(name = "animal_id")
    )
    private List<Animal> animals = new ArrayList<>();

    // Enum для статусов бронирования
    public enum BookingStatus {
        PENDING,      // Ожидает подтверждения
        CONFIRMED,    // Подтверждено
        ACTIVE,       // Активно (животное находится в гостинице)
        COMPLETED,    // Завершено
        CANCELLED,    // Отменено
        REJECTED      // Отклонено администратором
    }

    // Метод для расчета количества дней
    public int getNumberOfDays() {
        if (startDate == null || endDate == null) {
            return 0;
        }
        return (int) java.time.temporal.ChronoUnit.DAYS.between(startDate, endDate);
    }

    // Метод для проверки, активно ли бронирование сейчас
    public boolean isCurrentlyActive() {
        LocalDate today = LocalDate.now();
        return status == BookingStatus.ACTIVE &&
                startDate != null && endDate != null &&
                !today.isBefore(startDate) && !today.isAfter(endDate);
    }
}
}

